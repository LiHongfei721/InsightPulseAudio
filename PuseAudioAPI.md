### `get_binary_name`

获取调用本函数的进程的二进制文件名

```c
#include <stdio.h>
#include <unistd.h>

int main() {
    char buf[128] = "";
    ssize_t r = readlink("/proc/self/exe", buf, sizeof buf);
    if (r != -1) 
        printf("r: %ld, buf: %s\n", r, buf);
    else
	    perror("");

    return 0;
}
```

### `once`

被`MY_ONCE_BEGIN`和`MY_ONCE_END`包裹起来的代码在该进程的生命周期内只执行一次，即便是在多线程的情形下也只会执行一次。
在PulseAudio里有另外一种实现，没看懂。但像下面这样采用函数内部静态变量的实现似乎也可以。

还可以用`pthread_once()`来实现。

```c
#include <stdio.h>
#include <stdbool.h>
#include <stdlib.h>
#include <unistd.h>
#include <pthread.h>

#define MY_ONCE_BEGIN                                                   \
    do {                                                                \
        static bool once = true;                                        \
        if (once) {                                                     \
            once = false;
#define MY_ONCE_END                                                     \
        }                                                               \
    } while(0)

#define N_ITERATIONS    (1)
#define N_THREADS       (1000)

static int n = 0;
static pthread_barrier_t barrier;

static void once_func(void) {
    MY_ONCE_BEGIN {
        printf("o\n");
    } MY_ONCE_END;
}

static void* thread_func(void* arg) {
    ++n;
    /* 等各线程都到达这里时再放开栅栏 */
    pthread_barrier_wait(&barrier);
    once_func();
    return NULL;
}

int main() {
    int n_cpu = sysconf(_SC_NPROCESSORS_ONLN);
    if (n_cpu == 1) {
        printf("just one processor currently online. exit !!! \n");
        return EXIT_FAILURE;
    } else
        printf("%d processors currently online. continue ... \n", n_cpu);

    for (int i = 0; i < N_ITERATIONS; ++i) {
        pthread_t tids[N_THREADS];
        pthread_barrier_init(&barrier, NULL, N_THREADS);

        for (int j = 0; j < N_THREADS; ++j) {
            int r = pthread_create(&tids[j], NULL, thread_func, NULL);
            if (r) {
                perror("pthread_create:");
                EXIT_FAILURE;
            }
        }

        for (int j = 0; j < N_THREADS; ++j) 
            pthread_join(tids[j], NULL);

        pthread_barrier_destroy(&barrier);
    }

    return EXIT_SUCCESS;
}
```

### `pa_assert_cc`

仅在编译期使用的断言。
若编译时断言成功，那这段代码应该会被编译器优化掉，不会有什么运行时的开销。
若编译时断言失败，也会尽早报错，节省时间。

```c
#include <stdbool.h>

/* A compile time assertion */
#define pa_assert_cc(expr)                         \
    do {                                           \
        switch (0) {                               \
            case 0:                                \
            case !!(expr):                         \
                ;                                  \
        }                                          \
    } while (false)


int main() {
    int a = 0;
    char b = 0;

	/* error: case label does not reduce to an integer constant */
    pa_assert_cc(a >= b);						

	/* error: duplicate case value */
    pa_assert_cc(sizeof(b) >= sizeof(a));

	/* OK */
    pa_assert_cc(sizeof(a) >= sizeof(b));

	/* OK */
    pa_assert_cc(sizeof(int) >= sizeof(char));
    
    return 0;
}
```

### `PA_INT_TYPE_SIGNED`、`PA_INT_TYPE_MAX`、`PA_INT_TYPE_MIN`

在`<limits.h>`中也有整数类型最大值最小值的定义。

```c
#define PA_INT_TYPE_SIGNED(type) (!!((type) 0 > (type) -1))

#define PA_INT_TYPE_HALF(type) ((type) 1 << (sizeof(type)*8 - 2))

#define PA_INT_TYPE_MAX(type)                                          \
    ((type) (PA_INT_TYPE_SIGNED(type)                                  \
             ? (PA_INT_TYPE_HALF(type) - 1 + PA_INT_TYPE_HALF(type))   \
             : (type) -1))

#define PA_INT_TYPE_MIN(type)                                          \
    ((type) (PA_INT_TYPE_SIGNED(type)                                  \
             ? (-1 - PA_INT_TYPE_MAX(type))                            \
             : (type) 0))
```
