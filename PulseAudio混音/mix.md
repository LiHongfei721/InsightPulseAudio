# MIX

本文共有两部分，一是数字音频MIX的基本方法；二是MIX在PulseAudio中的典型应用场景。

## 1. 数字音频MIX的基本方法

两段数字音频MIX，直接捉对相加($m=a+b$)就可以达到效果了，并没有什么高深的算法在里面。棘手的地方在于软件处理上如果两个数字直接相加有可能溢出。针对这种溢出的可能，大概有下面这么四种对策：

1. $m=0.5a+0.5b$
2. $m=a+b-ab$
3. IGNORE(放任不理)
4. CLAMP(比最大的大就取最大，比最小的小就取最小)

### 第1种 $m=0.5a+0.5b$

把原有的声音缩小，然后再MIX。这样做当然不会溢出，但原来的两段声音MIX以后音量小了。如果原来的两段声音音量本来就比较小，再这么操作一翻，还不弄得听不见了。

### 第2种 $m=a+b-ab$

参考<https://blog.csdn.net/dxpqxb/article/details/78329403>。这种做法也可以保证两数相加不会溢出。假设$a$和$b$的取值范围都是$[0, 1]$，那么有：
$$
0 \leqslant (1-a)(1-b) = 1-a-b+ab
$$
所以$a+b-ab \leqslant 1$。虽然不会溢出，但$ab$这个乘积项可能会导致MIX以后的声音出现噪声吧。

### 第3种 IGNORE

忽略这种溢出的话，导致本来的很大的声音瞬间变得非常小，音量的突变大概率会引发杂音。

### 第4种 CLAMP

如果比最大值还大就取最大值，如果比最小值还小就取最小值。PulseAudio里面用的就是这种。原因的话，声音MIX以后溢出了，说明溢出前的音量已经很大很大了，实践中应该很少有这种场景。

![ignore vs clamp](./ignore_and_clamp.svg)

## 2. MIX在PulseAudio中的典型应用

当多个sink-inputs连接到一个sink上，就得调用`pa_mix()`了。在`pa_mix()`里一共有两个主要动作：先计算音量，再进行真正的MIX。

![mix sink-inputs](./mix.drawio.png)

### 2.1 `calc_stream_volumes_table[spec->format]()`

每条流有各自的音量，目标设备也有一个音量，就是一段音频数据要调整两次音量。这时为减小计算量应该先根据这两个音量算出一个等效的音量，具体操作可以参考"PulseAudio音量模型"一文。

![mix sink-inputs](./vol.drawio.png)

音频格式为float时的具体实现如下。`calc_linear_float_volume(linear, volume)`，这里面`volume`就是sink的音量，这一函数调用就是把sink各channel的音量转成方便计算的形式后填到`linear[]`这个数组里，此处不太理解的是为啥数组size要多出来一个`VOLUME_PADDING`。之后对于每条流每个声道，都作个音量乘法算个等效音量，就像上图那样。

```c
static void calc_linear_float_stream_volumes(pa_mix_info streams[], unsigned nstreams, const pa_cvolume *volume, const pa_sample_spec *spec) {
    unsigned k, channel;
    float linear[PA_CHANNELS_MAX + VOLUME_PADDING];

    pa_assert(streams);
    pa_assert(spec);
    pa_assert(volume);

    calc_linear_float_volume(linear, volume);

    for (k = 0; k < nstreams; k++) {

        for (channel = 0; channel < spec->channels; channel++) {
            pa_mix_info *m = streams + k;
            m->linear[channel].f = (float) (pa_sw_volume_to_linear(m->volume.values[channel]) * linear[channel]);
        }
    }
}
```

### 2.2 `do_mix_table[spec->format]()`

前面$m$条流$n$个声道的音量已经计算好了，把它记为矩阵$\boldsymbol{V}$，则$\boldsymbol{V}$中的元素应该是下面这样的：
$$
\boldsymbol{V} =
\begin{bmatrix}
v_{11} & v_{12} & \cdots & v_{1m} \\
v_{21} & v_{22} & \cdots & v_{2m} \\
\cdots & \cdots & \ddots & \vdots \\
v_{n1} & v_{m2} & \cdots & v_{nm} \\
\end{bmatrix}
$$

$m$条流每流$n$个声道的数据可以记为矩阵$\boldsymbol{D}$：
$$
\boldsymbol{D} =
\begin{bmatrix}
d_{11} & d_{12} & \cdots & d_{1m} \\
d_{21} & d_{22} & \cdots & d_{2m} \\
\cdots & \cdots & \ddots & \vdots \\
d_{n1} & d_{n2} & \cdots & d_{nm} \\
\end{bmatrix}
$$

把每个音声数据与其对应声道的音量相乘，再按照MIX算法，把同一声道不同流的数据加一起就好了，实际上就是先做个哈达玛积再做矩阵乘法。

哈达玛积：

$$
\boldsymbol{D} \odot \boldsymbol{V}
=
\begin{bmatrix}
v_{11}d_{11} & v_{12}d_{12} & \cdots & v_{1m}d_{1m} \\
v_{21}d_{21} & v_{22}d_{22} & \cdots & v_{2m}d_{2m} \\
\cdots & \cdots & \ddots & \vdots \\
v_{n1}d_{n1} & v_{m2}d_{n2} & \cdots & v_{nm}d_{nm} \\
\end{bmatrix}
$$

矩阵乘法(MIX)：

$$
\begin{bmatrix}
v_{11}d_{11} & v_{12}d_{12} & \cdots & v_{1m}d_{1m} \\
v_{21}d_{21} & v_{22}d_{22} & \cdots & v_{2m}d_{2m} \\
\cdots & \cdots & \ddots & \vdots \\
v_{n1}d_{n1} & v_{m2}d_{n2} & \cdots & v_{nm}d_{nm} \\
\end{bmatrix}

\begin{bmatrix}
1 \\
1 \\
\vdots \\
1 \\
\end{bmatrix}
=
\begin{bmatrix}
r_{11} \\
r_{21} \\
\vdots \\
r_{n1} \\
\end{bmatrix}
$$

float格式的实现如下，其他格式的实现也大同小异。就是数据与音量相乘再做累加，跟上面的叙述一样。

```c
static void pa_mix_float32ne_c(pa_mix_info streams[], unsigned nstreams, unsigned channels, float *data, unsigned length) {
    unsigned channel = 0;

    length /= sizeof(float);

    for (; length > 0; length--, data++) {
        float sum = 0;
        unsigned i;

        for (i = 0; i < nstreams; i++) {
            pa_mix_info *m = streams + i;
            float v, cv = m->linear[channel].f;

            if (PA_LIKELY(cv > 0)) {
                v = *((float*) m->ptr);
                v *= cv;
                sum += v;
            }
            m->ptr = (uint8_t*) m->ptr + sizeof(float);
        }

        *data = sum;

        if (PA_UNLIKELY(++channel >= channels))
            channel = 0;
    }
}
```
