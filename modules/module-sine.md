# module-sine

## 1 用途

如果加载该module，每次PulseAudio启动后会向目标sink播放固定频率的单频音。可以用于项目初期的调试环节，省去每次启动后手动播放声音的动作。也可以用来调查由于客户端数据不足而产生断音的不具合。

## 2 用法

可以在"/etc/pulse/system.pa"添加下面内容以加载该模块  
> load-module module-sine sink=pb_sink_mainaudio frequency=500  

加载时有两个可选参数：

- 目标sink，不指定的话就连接到默认sink
- frequency，不指定的话就采用默认的440 Hz

## 3 实现

module-sine作为一个module，是daemon的一部分，创建了一个sink input，这个sink input不断产生正弦波信号。这与客户端调用`pa_stream_write()`那套东西不同。

不考虑振幅和相位、频率为440 Hz的连续正弦波的表达式为
$$
x = sin(2{\pi}{\cdot}440{\cdot}t) 
$$

如果是频率440 Hz、采样率48000 Hz的离散正弦波呢，有

$$
x = sin(2{\pi}{\cdot}440{\cdot}\frac{i}{48000}) \\[2ex] 
$$
这样就有两种具体的实现方案了。

### 3.1 直接计算

根据上面式子可以很容易写出下面的实现。但这个实现有两个问题，一是对每个采样点都要进行计算，会占用一些计算资源；二是随着时间增加，变量`i`迟早会溢出。

```c
int freq = 440;
int sample_rate = 48000;
for (i = 0; ; ++i) 
    *(x++) = sin(2.0 * M_PI * freq * i / sample_rate);
```

### 3.2 周期延拓

因为正弦信号有周期性，可以先计算出数个周期的数据出来，之后直接复制前面的就可以了。这样做有三个优点：

1. 基本不会有变量溢出的风险
2. 只计算数个周期的数据，所以只使用很少的计算资源
3. 可以对同一片空间反复使用，节省空间开销

具体实现如下：

```c
int freq = 440;
int sample_rate = 48000;
float* f = malloc(sample_rate * sizeof(float));

for (int i = 0; i < sample_rate; ++i) 
    f[i] = sin(2.0 * M_PI * freq * i / sample_rate);
```

这里面`i`的取值范围是$[0, 48000)$。其实`i`并不需要48000这么大，取24000也可以，取12000也可以。因为正弦函数是以$2{\pi}$为周期的，所以只要保证$2{\pi}{\cdot}440{\cdot}{i}/{48000}$是$2{\pi}$的整数倍就可以了。也就是说要选取适当的$i$，使$440{\cdot}{i}/{48000}$的结果为正整数。这可以抽象为下面的问题：

> 问题1:  
> 对于正整数$f$(频率`freq`)，和正整数$r$(采样率`sample_rate`)，选取适当的$n$($i$的取值范围是$[0, n)$)，使$f{\cdot}n$能被$r$整除。

这个问题很好解，令$n=r$就可以了。  

那么再进一步：
> 问题2:  
> 对于正整数$f$和正整数$r$，试选取最小的正整数$n$，使$f{\cdot}n$能被$r$整除。

容易得到$f$和$r$的最大公约数$g$。则$f$可以表示$f=f_1g$，$r$可以表示为$r=r_1g$。则有：
$$
\frac{fn}{r}
= \frac{f_1 g {\cdot} n } { r_1 g }
= \frac{f_1n}{r_1}
$$
注意，$f_1$与$r_1$是互质的，所以上式中只要令$n=r_1$就得到问题2的解了。  

将上面的算法重新整理下：

 > s1. 求得$f$(频率`freq`)和$r$(采样率`sample_rate`)的最大公约数$g$；
 > s2. ${ n = r_1 = r / g }$

PulseAudio里使用的就是这样的算法。细微处的差别在于PulseAudio保证了$n$的下限，但没有刻意追求最小的$n$。

```c
static void calc_sine(float *f, size_t l, double freq) {
    size_t i;

    l /= sizeof(float);

    for (i = 0; i < l; i++)
        *(f++) = (float) 0.5f * sin((double) i*M_PI*2*freq / (double) l);
}

void pa_memchunk_sine(pa_memchunk *c, pa_mempool *pool, unsigned rate, unsigned freq) {
    size_t l;
    unsigned gcd, n;
    void *p;

    pa_memchunk_reset(c);

    gcd = pa_gcd(rate, freq);
    n = rate / gcd;

    l = pa_mempool_block_size_max(pool) / sizeof(float);

    l /= n;
    if (l <= 0) l = 1;
    l *= n;

    c->length = l * sizeof(float);
    c->memblock = pa_memblock_new(pool, c->length);

    p = pa_memblock_acquire(c->memblock);
    calc_sine(p, c->length, freq * l / rate);
    pa_memblock_release(c->memblock);
}
```
