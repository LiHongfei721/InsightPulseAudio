# resampler

PulseAudio的resampler有下面两种动作顺序，区别在于先remap还是先resample。格式相同时长相同通道数不同的音频resample时消耗的资源应该是有区别的。当输入通道数小于输出通道数时应该先resample再remap；当输入通道数大于输出通道数时应该先remap以减少通道数，再resample。

- format conv. -> remap -> resample -> lfe filter -> format conv.
- format conv. -> resample -> remap -> lfe filter -> format conv.

本文按照如下顺序组织：

1. format conv.
2. remap
3. resample
4. lfe filter

## 1 format conv.

确定重采样方法以后还要确定中间格式(work format)，具体实现见`choose_work_format()`。大体上说，重采样方法是与音频格式息息相关的，比如项目里使用的speex-fixed-4就只支持s16ne，有时希望重采样过程中保有较高的精度，那应该选择float32ne。

格式转换的核心思想就是等比转换，下面试举三例。

### 1.1 `s24 -> s16`

`a24 / (1 << 23) == b16 / (1 << 15)`，所以`b16 = a24 * (1 << 15) / (1 << 23)`，所以有`b16 = a24 >> 8`。在`to_s16ne_table[]`中的`pa_sconv_s24le_to_s16ne()`就是这样实现的。另外，关于右移8位这个运算还可以有别的理解。把24比特数转成16比特数，就是去掉8位，保留16位。保留哪16位，一定是MSB(Most Significant Bits)，高16位。

```c
void pa_sconv_s24le_to_s16ne(unsigned n, const uint8_t *a, int16_t *b) {
    pa_assert(a);
    pa_assert(b);

    for (; n > 0; n--) {
        *b = (int16_t) (READ24(a) >> 8);
        a += 3;
        b++;
    }
}
```

### 1.2 `s24 -> float32`

`a24 / (1 << 23) == f32 / 1.0`，所以有`f32 = 1.0 * a24 / (1 << 23)`，再换算一下`f32 = 1.0 * (a24 << 8) / (1 << 31)`。因为C语言里没有24bit的数据类型，只好把s24的数据存在32bit类型里，这样没有使用的高8位就都是0了，直接运算的话会把负的s24的数据弄成正的，是有问题的，所以拿到s24的数据后要先左移8位，把符号位放在正确的位置上。

```c
void pa_sconv_s24le_to_float32ne(unsigned n, const uint8_t *a, float *b) {
    pa_assert(a);
    pa_assert(b);

    for (; n > 0; n--) {
        int32_t s = READ24(a) << 8;
        *b = s * (1.0f / (1U << 31));
        a += 3;
        b++;
    }
}
```

### 1.3 `float32 -> s24`

PulseAudio的实现如下，先等比转换成s32，再逻辑右移8位。

```c
void pa_sconv_s24le_from_float32ne(unsigned n, const float *a, uint8_t *b) {
    pa_assert(a);
    pa_assert(b);

    for (; n > 0; n--) {
        float v = *a * (1U << 31);
        int32_t s = (int32_t) PA_CLAMP_UNLIKELY(llrint(v), -0x80000000LL, 0x7FFFFFFFLL);
        WRITE24(b, ((uint32_t) s) >> 8);
        a++;
        b += 3;
    }
}
```

另一种实现，直接等比转成s24，再根据符号处理多出来的8位。

```c
static int fix24(double d, int shift) {
    d = d * (1 << (23 - shift));
    d = MIN(8388607, d);
    d = MAX(-8388608, d);
    if (d < 0) d += 16777216;
    return (int)(SAT(d + 0.5, 0, 16777215));
}
```

## 2 remap

在PulseAudio里remap是指音频数据的声道的重映射。比如将一段单声道的声音转换成两声道，或者将一段单声道的声音转成4ch的声音。这是比较简单的场景，当涉及到5.1ch或者7.1ch的时候会复杂一些。

### 2.1 分类

在PulseAudio的`remap.c`里有多个remap函数，这些函数可以分为四类：

- 一对多
- 多对一
- arrange
- 全映射

#### 2.1.1 一对多

一对多remap的原理很简单，把原来单声道的数据复制一下就可以了。如果转成两声道就复制两份，如果转成4ch，就复制四份。

- 1 -> 2: e.g. `remap_mono_to_stereo_float32ne_c()`
- 1 -> 4: e.g. `remap_mono_to_ch4_s16ne_c()`

s32ne的mono to stereo具体实现如下，在第一个for循环中`n >> 2`等价于`n / 4`，就是把数据每四个算一组，可以把循环次数减少为原来的四分之一。第二for循环里的`n & 3`等价于`n % 4`，把每四个一组余下的那部分处理了。

```c
static void remap_mono_to_stereo_s32ne_c(pa_remap_t *m, int32_t *dst, const int32_t *src, unsigned n) {
    unsigned i;

    for (i = n >> 2; i; i--) {
        dst[0] = dst[1] = src[0];
        dst[2] = dst[3] = src[1];
        dst[4] = dst[5] = src[2];
        dst[6] = dst[7] = src[3];
        src += 4;
        dst += 8;
    }
    for (i = n & 3; i; i--) {
        dst[0] = dst[1] = src[0];
        src++;
        dst += 2;
    }
}
```

#### 2.1.2 多对一

多对一可以理解为是一对多的逆操作，就是把输入音源各声道的数据取个平均值作为映射后的数据。比如下面的stereo转mono就是这样。这个实现里因为是s32ne的格式，两个`int32_t`的整数直接相加可能会溢出，所以是先做除法再做加法。先除再加有两个问题，一是像注释里写的那样，因为C语言整数除法的性质，产生一定的误差，二是先除再加的过程里是两次除法一次加法，比通常求两个数平均数的先加再除的方法多了一次除法。

```c
static void remap_stereo_to_mono_s32ne_c(pa_remap_t *m, int32_t *dst, const int32_t *src, unsigned n) {
    unsigned i;

    for (i = n >> 2; i > 0; i--) {
        /* Avoid overflow by performing division first. We accept a
         * difference of +/- 1 to the ideal result. */
        dst[0] = (src[0]/2 + src[1]/2);
        dst[1] = (src[2]/2 + src[3]/2);
        dst[2] = (src[4]/2 + src[5]/2);
        dst[3] = (src[6]/2 + src[7]/2);
        src += 8;
        dst += 4;
    }
    for (i = n & 3; i; i--) {
        /* Avoid overflow by performing division first. We accept a
         * difference of +/- 1 to the ideal result. */
        dst[0] = (src[0]/2 + src[1]/2);
        src += 2;
        dst += 1;
    }
}
```

当音频格式为s16ne的时候事情会有所不同。两个`int16_t`整数相加时会先做整形提升，然后相加，然后再赋值给左边的变量，这样就不会有溢出的问题了。所以可以采用先加再除的方法，比s32ne的时候少了一次除法，效率上应该会快一些，精度上也不会有更大的损失。

```c
static void remap_stereo_to_mono_s16ne_c(pa_remap_t *m, int16_t *dst, const int16_t *src, unsigned n) {
    unsigned i;

    for (i = n >> 2; i > 0; i--) {
        dst[0] = (src[0] + src[1])/2;
        dst[1] = (src[2] + src[3])/2;
        dst[2] = (src[4] + src[5])/2;
        dst[3] = (src[6] + src[7])/2;
        src += 8;
        dst += 4;
    }
    for (i = n & 3; i; i--) {
        dst[0] = (src[0] + src[1])/2;
        src += 2;
        dst += 1;
    }
}
```

#### 2.1.3 arrange

PulseAudio里面就是一组`remap_arrange`开头的函数，其中s16ne to stereo的实现如下，可以看到`dst`指针每次循环递增两次，`src`指针每次循环递增`m->i_ss.channels`。实际上就是从`src`中选定`arrange[]`数组中指定的两个channels作为remap的结果`dst`。

```c
static void remap_arrange_stereo_s16ne_c(pa_remap_t *m, int16_t *dst, const int16_t *src, unsigned n) {
    const unsigned n_ic = m->i_ss.channels;
    const int8_t *arrange = m->state;
    const int8_t ic0 = arrange[0], ic1 = arrange[1];

    for (; n > 0; n--) {
        *dst++ = (ic0 >= 0) ? *(src + ic0) : 0;
        *dst++ = (ic1 >= 0) ? *(src + ic1) : 0;
        src += n_ic;
    }
}
```
![多对多](./remap_arrange.drawio.png)

#### 2.1.4 全映射(channels matrix)

为了应对各种声道映射的复杂场景，PulseAudio里还有一组`remap_channels_matrix_`开头的函数。这组函数的实现里，不再是简单的复制粘贴了，而是借助映射矩阵`map_table_`完成了从输入(remap前)到输出(remap后)的工作。这个映射矩阵`map_table_`里的元素，在实现里给取了个名叫`vol`，volume。仔细想想也能理解，对一段PCM音频数据做乘法，其实是调整volume。

`remap_channels_matrix_float32ne_c()`的实现如下，当音频格式为s16ne或者s32ne的时候，实现细节会有所不同，但原理其实是差不多的。

```c
static void remap_channels_matrix_float32ne_c(pa_remap_t *m, float *dst, const float *src, unsigned n) {
    unsigned oc, ic, i;
    unsigned n_ic, n_oc;

    n_ic = m->i_ss.channels;
    n_oc = m->o_ss.channels;

    memset(dst, 0, n * sizeof(float) * n_oc);

    for (oc = 0; oc < n_oc; oc++) {

        for (ic = 0; ic < n_ic; ic++) {
            float *d = dst + oc;
            const float *s = src + ic;
            float vol = m->map_table_f[oc][ic];

            if (vol <= 0.0f)
                continue;

            if (vol >= 1.0f) {
                for (i = n; i > 0; i--, s += n_ic, d += n_oc)
                    *d += *s;
            } else {
                for (i = n; i > 0; i--, s += n_ic, d += n_oc)
                    *d += *s * vol;
            }
        }
    }
}
```

### 2.2 remap背后的数学

前面把remap的分类介绍完了，现在可以再来想想remap到底做了啥。所谓remap，就是把一段本来有n个channels的输入映射成为有m个channels的输出。就是一个有n个元素的向量经过运算变成了一个含有m个元素的向量，这其实就是矩阵乘法。
remap mono to stereo:

$$
\begin{bmatrix}
    1\\
    1\\
\end{bmatrix}
\cdot s_{ch1} =
\begin{bmatrix}
    d_{ch1}\\
    d_{ch2}\\
\end{bmatrix}
$$

remap ch4 to mono:

$$
\begin{bmatrix}
    0.25 & 0.25 & 0.25 & 0.25\\
\end{bmatrix}
\cdot
\begin{bmatrix}
    s_{ch1}\\
    s_{ch2}\\
    s_{ch3}\\
    s_{ch4}\\
\end{bmatrix}
=
    d_{ch1}\\
$$

remap arrange to stereo:

$$
\begin{bmatrix}
    1 & 0 & 0 & 0\\
    0 & 1 & 0 & 0
\end{bmatrix}
\cdot
\begin{bmatrix}
    s_{ch1}\\
    s_{ch2}\\
    s_{ch3}\\
    s_{ch4}\\
\end{bmatrix}
=
\begin{bmatrix}
    s_{ch1} \\
    s_{ch2} \\
\end{bmatrix}
=
\begin{bmatrix}
    d_{ch1} \\
    d_{ch2} \\
\end{bmatrix}
$$

remap channels matrix:

$$
\begin{bmatrix}
    v_{11} & v_{12} & \cdots & v_{1n} \\
    v_{21} & v_{22} & \cdots & v_{2n} \\
    \vdots & \vdots & \ddots & \vdots \\
    v_{m1} & v_{m2} & \cdots & v_{mn} \\
\end{bmatrix}
\cdot
\begin{bmatrix}
    s_{ch1} \\
    s_{ch2} \\
    \vdots  \\
    s_{chn} \\
\end{bmatrix}
=
\begin{bmatrix}
    d_{ch1} \\
    d_{ch2} \\
    \vdots  \\
    d_{chm} \\
\end{bmatrix}
$$
可以看到，全映射是remap的一般情形，一对多、对多一、arrange是remap的特殊情形。无论哪种情形都可以借助矩阵工具表示出来。

### 2.3 实操

remap问题最终就归结为如何填充一个m行n列的映射矩阵(channels matrix，代码里就是`map_table_f[]`或`map_table_i[]`)。具体的填写算法在`resampler.c`中的`setup_remap()`函数的注释里写得足够详细了，本文不再赘述，下面进入实践的部分。

输入音频4 channels，分别是front-left、front-center、front-right、rear-center，希望remap成stereo。根据源码里的算法，此种情况下映射矩阵应该按如下方式填写：  

1. S:front-left -> D:left
2. S:front-right -> D:right
3. S:front-center，先乘个0.5的系数，然后再左右均分一下，
4. S:rear-center同S:front-center一样的处理

据此得到映射矩阵
$$
\begin{array}{c|cccc}
     & \text{front-left} & \text{front-center} & \text{front-right} & \text{rear-center}\\
    \hline
    \text{left} & 1 & 0.25 & 0 & 0.25 \\
    \text{right} & 0 & 0.25 & 1 & 0.25 \\
\end{array}
$$

为了避免因溢出产生的峰切/谷切，要保证每行数据的和不超过1.0，如果超过了，就归一化。
$$
\begin{array}{c|cccc}
     & \text{front-left} & \text{front-center} & \text{front-right} & \text{rear-center}\\
    \hline
    \text{left} & 0.667 & 0.167 & 0 & 0.167 \\
    \text{right} & 0 & 0.167 & 0.667 & 0.167 \\
\end{array}
$$

下面是PulseAudio的log片段，其中channel matrix与上述分析一致。  

> format.channels = "4"   
> format.channel_map = "\"front-left,front-center,front-right,rear-center\""  
> (  29.987|   0.000) D: [pulseaudio] resampler.c:   channels 4 -> 2 (resampling 2)  
> (  29.987|   0.000) D: [pulseaudio] resampler.c: Channel matrix:  
> (  29.987|   0.000) D: [pulseaudio] resampler.c:        I00   I01   I02   I03  
> (  29.987|   0.000) D: [pulseaudio] resampler.c:     +------------------------  
> (  29.987|   0.000) D: [pulseaudio] resampler.c: O00 | 0.667 0.167 0.000 0.167  
> (  29.987|   0.000) D: [pulseaudio] resampler.c: O01 | 0.000 0.167 0.667 0.167  

## 3 resample

PulseAudio里有多种重采样方法可供选择，有自行实现的(`trivial.c`)，有使用其他开源软件有源码的(ffmpeg)，也有使用开源库的(speex)。项目里默认的是speex-fixed-4，应该是效率跟效果折中来的吧。至于实际播放时到底使用的哪种，可以从log里看出来。

> D: [pulseaudio] resampler.c: Resampler:  
> D: [pulseaudio] resampler.c:   rate 48000 -> 16000 (method speex-fixed-4)  
> D: [pulseaudio] resampler.c:   format s16le -> s16le (intermediate s16le)  
> D: [pulseaudio] resampler.c:   channels 4 -> 1 (resampling 1)  
> D: [pulseaudio] resampler.c: Channel matrix:  
> D: [pulseaudio] resampler.c:        I00   I01   I02   I03  
> D: [pulseaudio] resampler.c:     +------------------------  
> D: [pulseaudio] resampler.c: O00 | 0.250 0.250 0.250 0.250  
> I: [pulseaudio] remap_neon.c: Using ARM NEON 4-channel to mono remapping  
> I: [pulseaudio] speex.c: Choosing speex quality setting 4.  

重采样的过程是很耗计算资源的，PulseAudio里已经在尽力减少重采样资源消耗了。当一条新流(sink-input)连接时，会根据流的采样率尝试修改相应sink的采样率。具体的实现就是sink.c里的`pa_sink_reconfigure()`，这个函数略长，里面有一些对corner case的处理，按下不表，咱们先只聚焦在修改采样率的部分。  

如果加载sink时仅指定了`default_rate`，那该sink的采样率就只有这一个了，没法改变。如果加载sink时同时指定了`default_rate`和`alternate_rate`，那该sink的采样率可以是这两个中的任意一个。看下面的代码段，声音的采样率被分成了两个系列，一个系列是8000、16000、32000、48000这种以4000为公约数的，另一系列是22050、44100、88200这种以11025为公约数的。与sink-input同一系列的采样率会被标记为`usable`。PulseAudio会优先采用`default_rate`。当`alternate_rate`可用而`default_rate`不可用时才会采用`alternate_rate`。利用这套机制时应该多加小心。如果sink的采样率与下游IC的采样率不一致，播放出来的声音会变调。

```c
    if (desired_spec.rate != spec->rate) {
        /* See if we can pick a rate that results in less resampling effort */
        if (default_rate % 11025 == 0 && spec->rate % 11025 == 0)
            default_rate_is_usable = true;
        if (default_rate % 4000 == 0 && spec->rate % 4000 == 0)
            default_rate_is_usable = true;
        if (alternate_rate % 11025 == 0 && spec->rate % 11025 == 0)
            alternate_rate_is_usable = true;
        if (alternate_rate % 4000 == 0 && spec->rate % 4000 == 0)
            alternate_rate_is_usable = true;

        if (alternate_rate_is_usable && !default_rate_is_usable)
            desired_spec.rate = alternate_rate;
        else
            desired_spec.rate = default_rate;
    }
```

## 4 lfe filter

这一步不是必须的。在remap那一步，如果输入通道没有LFE，输出通道有LFE，那按照处理流程应该把输入通道混一起作为输出的LFE通道的数据。在这上面再加上LPF和HPF的组合，就成了lfe filter。

回到项目里，进入DSP的声音如果是stereo的，在DSP内部是这样的处理：left -> FL/RL/SubWL; right -> FR/RR/SubWR，GlobalDA上就是这样做的。也可按照PulseAudio里面的处理，左边的归左边，右边的归右边，左右加起来作为LFE：left -> FL/RL; right -> FR/RR; (left + right) -> SubWoofer，19市贩上就是这样做的。

## 5 优化

音频处理的数据量很大，实时性要求又高，适当的优化是必要的，也是必须的。除了前面介绍过的C语言层面的各种实现细节，PulseAudio还以内嵌汇编实现了ARM-NEON优化，因为不懂，所以没法深入介绍了。

单纯从实现上看，所谓音频的各种处理不过是对每个音频数据做乘法和加法。落实到代码上，左右不过是`for`循环的事。这样的话，似乎可以考虑采用OpenMP来实现并行计算。优化效果不错，比之ARM-NEON更容易入手。
