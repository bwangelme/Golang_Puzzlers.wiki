Go 语句及其执行规则

## Go 语言并发编程模型

+ G(Goroutine): Go 语言向用户提供的用户级线程 Goroutine
+ P(Processor): Goroutine 的调度器，将 Goroutine 和 系统级线程对应起来
+ M(Machine): 系统级线程

通过`Processor`，`Goroutine`和`Machine`可以存在多对多的关系。

![](https://passage-1253400711.cos-website.ap-beijing.myqcloud.com/2019-02-24-093942.jpg)

## 运行 Goroutine 过程

执行一条`go`语句的时候，
1. Go 语言的运行时系统会先视图从某个存放空闲`G`的队列中取到一个空间`G`，
2. 使用`G`包装这个`go`函数，然后再把`G`放到可运行`G`的队列中。
3. Go 语言运行时系统把 可运行`G`队列 中的 G 按照先入先出的顺序来执行。

## Example

+ 变量 i 是在 Goroutine 运行的时候从 for 循环中捕获的。由于 Goroutine 的运行时间不确定，所以变量 i 被捕获的时间也不确定，每个 Goroutine 输出的`i`可以是从0到10中的任意一个值(输出0的可能性不太大，因为 Goroutine 的运行是滞后于调用它的 go 语句的)。

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	for i := 0; i < 10; i++ {
		go func() {
			fmt.Println(i)
		}()
	}

	time.Sleep(3 * time.Second)
}
// 4
// 10
// 10
// 10
// 9
// 10
// 10
// 10
// 10
// 10
```

+ 闭包捕获的是函数定义时其外部的变量
+ 作者对于加`Sleep`的解释
> Go语言调度goroutine是准抢占式的，虽然会防止某个goroutine运行太久，并做换下处理。但是像简单的死循环这种有可能会换下失败，尤其是windows下，这跟操作系统的底层支持有关。不过一般情况下不用担心。

```go
package main

import (
	"fmt"
	"sync/atomic"
	"time"
)

func main() {
	var count uint32
	trigger := func(i uint32, fn func()) {
		for {
			if n := atomic.LoadUint32(&count); n == i {
				fmt.Println("Trigger Num is", i)
				fn()
				atomic.AddUint32(&count, 2)
				break
			}
			time.Sleep(time.Nanosecond) //TODO: 没有 sleep 有时候会出现死锁的情况
		}
	}
	for i := uint32(0); i < 5; i++ {
		go func(i uint32) {
			// 闭包捕获的是函数定义时其外部函数的变量，例如这里捕获的是i，而不是i*2
			fn := func() {
				fmt.Println(i)
			}
			trigger(i*2, fn)
		}(i)
	}
	trigger(10, func() {})
}

// Out
// Trigger Num is 0
// Catch the num 0
// Trigger Num is 2
// Catch the num 1
// Trigger Num is 4
// Catch the num 2
// Trigger Num is 6
// Catch the num 3
// Trigger Num is 8
// Catch the num 4
// Trigger Num is 10
```

## 通道

`struct{}`类型值的表示方法只有一个：`struct{}{}`，它占用的空间是0字节。确切地说，这个值在整个 Go 程序中只会存储一份。