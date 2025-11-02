# PulseAudio基础设施之mainloop

## 0 前言

`pa_mainloop`是PulseAudio中非常重要的基础设施，可以提供timer、异步io、defer三种功能。在PulseAudio中有两种实现方案，一个是基于glib的，另一个是基于`poll()`、`pipe()`等api的。本文仅讨论第二种。

## 1 前置知识

### `int poll(struct pollfd *fds, nfds_t nfds, int timeout);`

poll()函数的详细信息请参考linux man page。需要指出的是`poll()`是一个阻塞的函数，直到`timeout`。mainloop里的time_event正是利用这个timeout实现的。

### `int pipe(int pipefd[2]);`

通常用来在具有亲缘关系的进程间进行通信，但也可以自己跟自己通信。如下示例代码，创建一根匿名管道，从`fd[1]`写入，从`fd[0]`读出。

```C
#include <stdio.h>
#include <string.h>
#include <unistd.h>

int main(void) { 
   int fd[2];
   pipe(fd);
 
   const char* string = "Hello, world!\n";
   write(fd[1], string, strlen(string)); 
   
   char readbuffer[80];
   int nbytes = read(fd[0], readbuffer, sizeof(readbuffer));
   printf("Received string: %s", readbuffer);
   
   return(0);
}
```

## 2 使用方法

具体的用法可以参考两个文件：

- mainloop.h，mainloop的接口抽象和注释；
- **mainloop-test.c**，基于libcheck框架写的测试，里面有time_event/defer_event/io_event三种case。

使用`pa_mainloop_new()`创建一个`pa_mainloop`对象，使用`pa_mainloop_free()`销毁一个`pa_mainloop`对象。
mainloop过程中的三个主要步骤：

1. pa_mainloop_prepared()，根据相关flag做一些清理工作，计算timeout，设置要监控的文件描述符集
2. pa_mainloop_poll()，查看`n_enabled_defer_events`或者调用`poll`(也可能是`epoll()`、`select()`)
3. pa_mainloop_dispatch()，根据2中`poll()`的结果调用相应的callback(`dcb()`、`tcb()`、`iocb()`)

如果只想mainloop迭代一次，可以调用`pa_mainloop_iterate()`，这个api就是对上面那三个主要步骤的依次调用：

```C
int pa_mainloop_iterate(pa_mainloop *m, int block, int *retval) {
    int r;
    pa_assert(m);

    if ((r = pa_mainloop_prepare(m, block ? -1 : 0)) < 0)
        goto quit;

    if ((r = pa_mainloop_poll(m)) < 0)
        goto quit;

    if ((r = pa_mainloop_dispatch(m)) < 0)
        goto quit;

    return r;

quit:
    if ((r == -2) && retval)
        *retval = pa_mainloop_get_retval(m);
    return r;
}
```

如果想要mainloop一直跑就调用`pa_mainloop_run()`：

```C
int pa_mainloop_run(pa_mainloop *m, int *retval) {
    int r;

    while ((r = pa_mainloop_iterate(m, 1, retval)) >= 0)
        ;

    if (r == -2)
        return 1;
    else
        return -1;
}
```

## 3 源码分析

### 3.1 数据结构`pa_mainloop`

```C
struct pa_mainloop {
    /* 三个链表，io_events, time_events, defer_events */
    PA_LLIST_HEAD(pa_io_event, io_events);
    PA_LLIST_HEAD(pa_time_event, time_events);
    PA_LLIST_HEAD(pa_defer_event, defer_events);

#if 1
    /**
     * 按注释的说法，只要在同一个线程里使用main loop object，pa_mainloop就是线程安全的。 
     * 那在两个线程里使用的话就不安全了，所以yanhp在这里加了三个mutex。-_- */
    pa_mutex *io_mutex;
    pa_mutex *time_mutex;
    pa_mutex *defer_mutex;
#endif

    unsigned n_enabled_defer_events, n_enabled_time_events, n_io_events; /* 计数器 */
    unsigned io_events_please_scan, time_events_please_scan, defer_events_please_scan;

    bool rebuild_pollfds:1;
    struct pollfd *pollfds; /* poll()的参数 */
    unsigned max_pollfds, n_pollfds;

    pa_usec_t prepared_timeout;
    pa_time_event *cached_next_time_event;

    pa_mainloop_api api;

    int retval;
    bool quit:1;

    int wakeup_pipe[2];  /* pipe()的参数 */
    int wakeup_pipe_type;

    enum {
        STATE_PASSIVE,
        STATE_PREPARED,
        STATE_POLLING,
        STATE_POLLED,
        STATE_QUIT
    } state;

    pa_poll_func poll_func; /* select() / poll() / epoll() */
    void *poll_func_userdata;
    int poll_func_ret;
};

typedef struct pa_mainloop pa_mainloop;
```

### 3.2 `pa_mainloop_api`分析

```C
static const pa_mainloop_api vtable = {
    .userdata = NULL,

    .io_new = mainloop_io_new,
    .io_enable = mainloop_io_enable,
    .io_free = mainloop_io_free,
    .io_set_destroy = mainloop_io_set_destroy,

    .time_new = mainloop_time_new,
    .time_restart = mainloop_time_restart,
    .time_free = mainloop_time_free,
    .time_set_destroy = mainloop_time_set_destroy,

    .defer_new = mainloop_defer_new,
    .defer_enable = mainloop_defer_enable,
    .defer_free = mainloop_defer_free,
    .defer_set_destroy = mainloop_defer_set_destroy,
 
    .quit = mainloop_quit,
};
```

针对io/timer/defer有三组相应的api，这三组api大同小异。

#### 3.2.1 `io_new(); time_new(); defer_new()`

在`io_new(); time_new(); defer_new()`里共通的动作：

- 创建相应的事件
- 把建立好的事件插入相应的链表
- 各自的计数加1，
- 调用`pa_mainloop_wakeup()`向`wakeup_pipe[1]`里写入数据，以触发一次mainloop。

特别地，`io_new()`会要求传入一个文件描述符，同时会把`rebuild_pollfds`置为`true`，这样在`pa_mainloop_prepared()`时会重新构建`pollfds`数组，就是除了原来要监控的`wakeup_pipe[0]`之外还要再加上`io_new()`时追加的文件描述符。

`time_new()`每个timer都有对应的触发时间，在`pa_mainloop_prepared()`里会遍历`time_events`链表，选其中时间最近的计算`prepared_timeout`，这个`prepared_timeout`会在`pa_mainloop_poll()`里用到。

#### 3.2.2 `io_enable(); time_restart(); defer_enable()`

enable或者disable的时候会设置相应的flag，加加或者减减相应的计数器，适时调用`pa_mainloop_wakeup()`。`pa_mainloop`里的`time_event`默认是一次性的，如果想要一个周期性的timer，可在相应的`time_event`的callback里调用`time_restart()`。

#### 3.2.3 `io_free(); time_free(); defer_free()`

共通动作：
置`dead`为`true`，`event_please_scan++`，在mainloop下一次调用`pa_mainloop_prepare()`时会`scan_dead()`进行相应的清理工作，将已经dead的事件从链表中去掉。
特别地，相应的计数器**可能**会有变化，在`io_free()`时还会调用`pa_mainloop_wakeup()`立刻唤醒一次mainloop。

## 4 拾遗

- `pa_init_i18n()`不是18禁，是英文单词internationalization的首末字符i和n，18为中间的字符数。
- `llist.h`，低耦合的基于宏的双链表实现 `/* Some macros for maintaining doubly linked lists */`
- A unit testing framework for C. <https://libcheck.github.io/check/>
- afw_timer是基于`usleep()`实现的，但`usleep()`与`poll()`的优劣不太好比较
