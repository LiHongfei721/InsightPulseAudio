# module-role-ducking

<https://www.freedesktop.org/wiki/Software/PulseAudio/Documentation/User/Modules/#module-role-ducking>

This module lowers the volume of less important streams when a more important stream appears, and raises the volume back up once the important stream has finished (this is called "ducking"). The decision whether a stream has high or low priority is made based on the stream role (the media.role property). By default, "music" and "video" streams are ducked, and "phone" streams trigger the ducking.

## trigger_roles

Comma separated list of roles that will trigger ducking.

## ducking_roles

Comma separated list of roles that will be ducked.

## global

A boolean. If true, ducking will be applied to all streams that have a ducking role. If false, ducking will be applied only to streams that are connected to the same device as the triggering stream.

## volume

Attenuation to be used while ducking. The value can be given either as a percentage (for example, "40%"), in decibels (for example, "-20dB") or as a plain integer between 0 and 65536 (this is the representation that PulseAudio uses for volume internally).

## 理解

“ducking”在英汉词典中有“钻入水中，闪避，急速的低头”的意思，意义上还是很贴切的。  

实现上是在`pa__init()`里针对下事件分别挂了钩子，用以监控trigger_roles的appears和finished。

- `PA_CORE_HOOK_SINK_INPUT_PUT`
- `PA_CORE_HOOK_SINK_INPUT_UNLINK`
- `PA_CORE_HOOK_SINK_INPUT_MOVE_START`
- `PA_CORE_HOOK_SINK_INPUT_MOVE_FINISH`

从相应的回调函数继续往里看，是在`sink-input.c`里调用了`pa_sink_input_add_volume_factor()`，最终修改了`i->thread_info.soft_volume`。所以，这个"ducking"就是调音量。  
但PulseAudio对于所有对象(`sink-input`、`sink`等)音量调整的实现都有个小问题，没有fade效果。比如对于一个`sink-input`，利用`pactl set-sink-input-volume`先调整到原来的120%，再调整到原来的30%，可以明显听到音量瞬间变化产生的杂音。  
对策就是在调整音量的时候加上fade效果，让音量渐渐产生变化。具体实现上至少要考虑下面两个点：
1. mute和volume都是声音的某种状态，是个瞬态过程，但fade是一个渐变过程。这里面会导致实现复杂的地方在于，fade过程中又来了一次音量调整请求，这时候该如何处理。排队做的话，会给人感觉音量调整产生的效果慢；旧的不管，只做新的，还是容易出来音量的突然变化。
2. 以对应AK7738和PM9015A的经验来说，mute和volume对应的是同一个寄存器，mute就是把volume调到最小。但在PulseAudio里，mute和volume是分别实现的。mute的底层实现是`memset()`，volume的实现是音声数据与音量的相乘。两个都要fade的话，处理上也会变得复杂一些。