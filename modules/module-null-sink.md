# module-null-sink

https://www.freedesktop.org/wiki/Software/PulseAudio/Documentation/User/Modules/#module-null-sink  

Provides a simple null sink. All data written to this sink is silently dropped. This sink is clocked using the system time. All sinks have a corresponding "monitor" source which makes the null sink a practical way to plumb output to input.

In addition to the common sink arguments (`sink_name`, `sink_properties`, `format`, `rate`, `channels` and `channel_map`), this module supports the following arguments:

##### formats

**Since 13.0.** List of encoding formats, separated by semicolons. For example: `pcm;ac3-iec61937` allows applications to play normal PCM or AC3-encoded audio to the null sink. See [supported audio formats](https://www.freedesktop.org/wiki/Software/PulseAudio/Documentation/User/SupportedAudioFormats/) for possible values. By default the null sink accepts only PCM audio.

这个null-sink的作用与"/dev/null"异曲同工，默默的吃掉传过来的数据。可以对它稍加改造，把写到这个sink的音声数据存到文件里。具体做法在`pa_sink_render()`的调用后面追加如下代码：

```c
     ptr = pa_memblock_acquire(chunk.memblock);
     if (fp = fopen(u->file, "a+")) {
         fwrite((uint8_t*)ptr + chunk.index, chunk.length, 1, fp);
         fclose(fp);
     }
     pa_memblock_release(chunk.memblock);
```

为了调试起来更加方便，可以给这个module追加一个file的可选参数，用来指定音频数据写入的具体文件。具体的实现见module-null-sink.c。