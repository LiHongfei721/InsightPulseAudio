# PulseAudio实用手册

本文的写作目的有两个：一是厘清四个PulseAudio中的基本概念；二是介绍一下pacat、pactl两大调试工具。所以会有解释说明的文字，不会有源码层面的分析。

## 1. 四个基本概念

### sink / source / sink-input / source-output

如果把音频流比作河流的话，那sink就相当于大海，是流的目的和归宿，source就相当于河流的源头，是流的开始和起源。流入大海的流就叫sink-input，从源头流出来的流就叫source-output。

回到PulseAudio的层面，sink就是用来播放的设备，sink-input就是播放的流，播放的过程就是创建一个sink-input，并把它连接到相应的sink上。对比一下可以很容易的理解，source就是录音的设备，source-output就是录音的流，录音的过程就是创建一个source-output，并把它连接到相应的source上。

![avatar](./device-stream.drawio.png)

sink/source/sink-input/source-output可以用name作标识，也可以用index作标识。index是从0开始，依次递增的，且不会被回收利用。对于回放的流，sink-input 0一定是比sink-input 1更早创建的，如果sink-input 0播放完了，sink-input 1还在继续播放，此时再创建一个新的sink-input用于回放，那它的index是2而不是0。

### [modules](https://www.freedesktop.org/wiki/Software/PulseAudio/Documentation/User/Modules/#pulseaudiomodules)

PulseAudio启动时会加载各种modules，daemon与modules相互配合一起成为声音系统作为底层设备的封装为上层提供服务。modules实际上是一些动态链接库，在"/usr/lib/pulse-10.0/modules"目录下。本节随便捡几个modules来介绍。

#### module-alsa-sink / module-alsa-source

ALSA设备在PulseAudio层面的逻辑抽象，alsa-sink用来回放声音，alsa-source用来录制声音。

#### module-null-sink / module-null-source

类似于"/dev/null"，把sink-input连接到null-sink上就好像往黑洞里播放声音，啥也听不见。把source-output连接到null-source上的话，只会录回来一堆静音数据。

#### module-virtual-sink

一个虚拟的设备，具体的作用在本文后面的部分再加以说明。

#### module-sine

该module会创建一个sink-input，往指定的sink播放正弦波。

#### module-loopback

source是用来录制声音的设备，sink是用来播放声音的设备，如果把声音录到以后不多加处理，直接想播出去的话，就可以使用module-loopback了。

## 2. 两大调试工具

### 2.1 pacat 

pacat是PulseAudio提供的用来播放和录制声音的命令行工具，跟ALSA下的aplay和arecord的作用类似，具体的用法可以通过"pacat -h"来查看。这里不再赘述。
  
### 2.2 pactl 

pactl是PulseAudio提供的控制命令，可以对正在工作对象进行各种各样的控制，具体用法见帮助文档。下面列几个常用的。

#### 2.2.1 pactl list

列出PulseAudio管理的对象的信息。可以是设备(sink / source)的信息，可以是流的信息(sink-input / source-output)。基本上一个声音对象的所有属性都会体现在这些信息里。volume / mute / channels / sample-rate / format / latency等等，对于每个对象还有name和index，对于流还可以看到它所连接的设备，可以查看创建该流的二进制程序路径。如果只输入了"pactl list"，后面什么都没加，那就会把所有的信息都罗列出来。总之，用好"pactl list"命令可以非常方便地掌握PulseAudio目前的状态。

- pactl list sinks                 
- pactl list sources
- pactl list sink-inputs
- pactl list source-outputs
- pactl list

#### 2.2.2 pactl load-module / pactl unload-module

前面说了各module是PulseAudio启动的时候加载的。在PulseAudio运行以后也可以通过"pactl load-module"来手动加载，如果看哪个module不顺眼，也可以通过"pactl unload-module"手动卸载。

#### 2.2.3 pactl move-(sink-input|source-output) ("#N SINK|SOURCE")

如下图所示，sink-input 0连接到了sink 0上，sink-input 1连接到了sink 1上，这时如果想让sink-input 1与sink-input 0都从sink 0输出的话，可以在命令行上输入"pactl move-sink-input 1 0"，该命令执行完毕后就成了下图右边的样子。此时sink-input 0和sink-input 1两种声音被PulseAudio混合后从sink 0播了出去，而sink 1因为没有流连接到它上头，从`PA_SINK_RUNNING`变成了`PA_SINK_IDLE`。

![avatar](./move-sink-input.drawio.png)
挪的过去就挪的回来，可以用“pactl move-sink-input 1 1"回到上图左边的状态。

在各source间move-source-output的情景与回放的情形类似，不再多说。

#### 2.2.3 mute / volume

对于任何场景下声音的回放和录制几乎都不能没有音量控制和静音控制。可以使用如下pactl命令控制sink/source/sink-input/source-output的音量和是否mute。对于volume的参数，可以是一个百分数，也可以是一个分贝值，还可以是一个[0, 65535]间的整数。之所以提供这么多的选择，与PulseAudio的音量模型有关，本文不多加分析。对于mute的参数，0是mute off，1是mute on，toggle是在on/off间切换。

- pactl set-(sink|source)-volume ("NAME|#N VOLUME [VOLUME ...]")
- pactl set-(sink-input|source-output)-volume ("#N VOLUME [VOLUME ...]")
- pactl set-(sink|source)-mute ("NAME|#N 1|0|toggle")
- pactl set-(sink-input|source-output)-mute ("#N 1|0|toggle")

从实现的角度看，调整音量就是对PCM格式的音频数据做乘法。如下图所示，一个sink上只连接了一个sink-input，那调整sink的音量和调整sink-input的音量并没有本质区别。

![avatar](./one-sink-one-input.drawio.png)

如下图所示，一个sink上面连接了两个sink-input，此时调整sink的音量，会使两种声音的音量一同变化。如果不想两种声音的音量一起变化，可以固定sink的音量为0 dB，分别调整sink-input 0和sink-input 1的音量。

![avatar](./one-sink-two-inputs.drawio.png)

如下图所示，sink-input 0连接到virtual  sink 0上，sink-input 1连接到virtual sink 1上，再把两个virtual sink的输出作为最终sink的输入。此时可以固定sink-input 0和sink-input 1的音量，分别调整vritual sink 0、virtual sink 1、final sink的音量，也可以实现分别调整两个声音音量的目的。

![avatar](./virtual-sink.drawio.png)
