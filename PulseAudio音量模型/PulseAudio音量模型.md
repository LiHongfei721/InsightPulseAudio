# PulseAudio音量模型

## 0 引言

对于任何一个跟声音相关的软件/硬件，音量无疑都是非常重要的东西。太小听不见，太大有损听力。对数字音频来说大音量时还可能有失真。对车机来说，大音量机器功率也相应增大，增加电力消耗。所以了解一些音量相关的知识还是很有必要的。本文将一窥PulseAudio的音量实现。

## 1 PulseAudio里的四种音量

PulseAudio里有四种音量，这四种音量是等价的，可以使用`volume.h`中的api进行相互换算。

### 2.1 `volume`

`volume`是PulseAudio里基本的音量表示，属于`pa_volume_t`类型，相关定义见下面的代码段。

```C
/** Volume specification:
 *  PA_VOLUME_MUTED: silence;
 * < PA_VOLUME_NORM: decreased volume;
 *   PA_VOLUME_NORM: normal volume;
 * > PA_VOLUME_NORM: increased volume */
typedef uint32_t pa_volume_t;

/** Normal volume (100%, 0 dB) */
#define PA_VOLUME_NORM ((pa_volume_t) 0x10000U)

/** Muted (minimal valid) volume (0%, -inf dB) */
#define PA_VOLUME_MUTED ((pa_volume_t) 0U)

/** Maximum valid volume we can store. \since 0.9.15 */
#define PA_VOLUME_MAX ((pa_volume_t) UINT32_MAX/2
```

### 2.2 `persent`

就是2.1中的`volume`与`PA_VOLUME_NORM`的比。

### 2.3 `linear`

`linear`与`percent`和`volume`之间的关系如下：
$$
v_l=p^3=(\frac{v_v}{n})^3
$$
其中，$v_l$为`linear`，$p$为`percent`，$v_v$为`volume`，$n$为`PA_VOLUME_NORM`。

### 2.4 `decibel`

就是通常意义上的分贝(dB)。
$$
v_d=20log_{10}(v_l)=20log_{10}(\frac{v_v}{n})^3
$$
其中，$v_d$为`decibel`，$v_l$为`linear`，$v_v$为`volume`，$n$为`PA_VOLUME_NORM`。

### 2.5 `linear`、`decibel`图示

如左下图所示，`linear`音量是`percent`音量的立方。而`decibel`与`percent`的关系如右下所示，当音量比较小的时候，调整一定的比例，音量应该迅速蹿升，从静音很快地变化到能被听见。当音量已经比较大时，调整一定比例就可以变化的相对平缓一些了。
![avatar](./volume.png)

## 2 PCM音频的音量调整

一段PCM格式的数字音频，如果要将音量调大(小)，只要把这段音频里的每个数据都调**大(小)**。实操的话，只要乘以相应的系数就可以了。这个系数就是前文提到的PulseAudio四种音量里的`linear`。

### 3.1 只调整一次音量

对于一段音频$s$，调整音量后得到$r$，则
$$
r=sv_l=s(\frac{v_v}{n})^3
$$
其中，$v_l$为`linear`，$v_v$为`volume`，$n$为`PA_VOLUME_NORM`，画成框图的话：

![avatar](./1block.png)

### 3.2 先后调整两次音量

如果一段音频$s$，先调整了音量$v_{v1}$，又调整了$v_{v2}$，则最终的$r$：
$$
r=s(\frac{v_{v1}}{n})^3(\frac{v_{v2}}{n})^3
$$
用框图表示：

![avatar](./2block.png)

这样子处理当然没有什么问题，但对于同一段音频，经过一个音量调整块需要做$N$次运算(跟音频格式、时长等有关)，经过两个音量调整块的话就需要$2N$次运算。这种情况是可以优化的，只要运用乘法结合律改变一下运算顺序就可以了。这样无论这段音频经过几个音量调块，算法的时间复杂度都是不变的。
$$
r=s(\frac{v_{v1}}{n})^3(\frac{v_{v2}}{n})^3=s[(\frac{v_{v1}}{n})^3(\frac{v_{v2}}{n})^3]
$$

### 3.3 `pa_sw_volume_multiply()`

可能是出于编码实践方面的考量，对于一段音频先后经过几个音量调整块的情况，PulseAudio里采用了一种等效音量的做法，其目的也是在降低多次音量调整的时间复杂度。
对于一段音频$s$，先调整了音量$v_{v1}$，又调整了音量$v_{v2}$，得到了最终的$r$。那么，完全可以想象有一个等效音量$v_e$，使得同样的$s$，调整音量$v_e$后得到同样的$r$。
$$
\begin{cases}
\begin{aligned}
& r = s(\frac{v_{v1}}{n})^3(\frac{v_{v2}}{n})^3\\
& r = s(\frac{v_e}{n})^3\\
\end{aligned}
\end{cases}
$$
由此可以得出，
$$
(\frac{v_e}{n})^3 = (\frac{v_{v1}}{n})^3(\frac{v_{v2}}{n})^3
$$
进一步，
$$
v_e = \sqrt[3]{(\frac{v_{v1}}{n})^3 \cdot (\frac{v_{v2}}{n})^3} \cdot n = \frac{v_{v1} v_{v2}}{n}
$$
反映到代码上，

```C
pa_volume_t pa_sw_volume_multiply(pa_volume_t a, pa_volume_t b) {
    uint64_t result;

    pa_return_val_if_fail(PA_VOLUME_IS_VALID(a), PA_VOLUME_INVALID);
    pa_return_val_if_fail(PA_VOLUME_IS_VALID(b), PA_VOLUME_INVALID);

    /* cbrt((a/PA_VOLUME_NORM)^3*(b/PA_VOLUME_NORM)^3)*PA_VOLUME_NORM = a*b/PA_VOLUME_NORM */

    result = ((uint64_t) a * (uint64_t) b + (uint64_t) PA_VOLUME_NORM / 2ULL) / (uint64_t) PA_VOLUME_NORM;

    if (result > (uint64_t)PA_VOLUME_MAX)
        pa_log_warn("Volume exceeds maximum allowed value and will be clipped. Please check your volume settings.");

    return (pa_volume_t) PA_CLAMP_VOLUME(result);
}
```

## 3 MUTE ON

PulseAudio的音量模型到此介绍完毕，关于不同通道、不同位深、有符号/无符号、整型/浮点型、大端/小端等不同音频格式的细致处理，可以去看源码。  

最后再说一个mute on的事。从对应AK7738和PM9015A的经验来看，mute和volume设定的是同一个寄存器，mute on就是把volume调到最小。但PulseAudio的实现不是这样的。上面讲过，调volume就是对音频数据做乘法。mute on如果也这样实现的话，有点浪费算力了。因为对于给定的音频格式，不用做乘法也知道mute on时对应的数据是啥，直接调用`memset()`就可以了。但不要想当然的以为是`memset(void *s, 0, size_t n)`，不同格式下对应mute on时的音频数据并不都是0。具体见下面代码段里`silent_byte()`的实现。

```c
static uint8_t silence_byte(pa_sample_format_t format) {
    switch (format) {
        case PA_SAMPLE_U8:
            return 0x80;
        case PA_SAMPLE_S16LE:
        case PA_SAMPLE_S16BE:
        case PA_SAMPLE_S32LE:
        case PA_SAMPLE_S32BE:
        case PA_SAMPLE_FLOAT32LE:
        case PA_SAMPLE_FLOAT32BE:
        case PA_SAMPLE_S24LE:
        case PA_SAMPLE_S24BE:
        case PA_SAMPLE_S24_32LE:
        case PA_SAMPLE_S24_32BE:
            return 0;
        case PA_SAMPLE_ALAW:
            return 0xd5;
        case PA_SAMPLE_ULAW:
            return 0xff;
        default:
            pa_assert_not_reached();
    }
}

void* pa_silence_memory(void *p, size_t length, const pa_sample_spec *spec) {
    pa_assert(p);
    pa_assert(length > 0);
    pa_assert(spec);

    memset(p, silence_byte(spec->format), length);
    return p;
}
```

## 参考文献：

1. https://docs.microsoft.com/en-us/windows/win32/coreaudio/audio-tapered-volume-controls
2. http://www.robotplanet.dk/audio/audio_gui_design/
3. https://www.dr-lex.be/info-stuff/volumecontrols.html