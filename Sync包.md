## 基础概念

+ `race condition`: 竞态条件，值得是多个线程竞争同一个资源
+ `critical section`: 临界区，多个并发运行的线程对共享资源的访问完全是并行的，只要一个代码片段需要实现对共享资源的串行化访问，就可以被视为一个临界区。
+ `mutual exclusion`: 互斥量，用来保护共享资源的同步工具

## 使用互斥锁的注意事项

1. 不要重复锁定互斥锁(一个锁用来锁定一个临界区或者一组相关临界区，不要让同一个锁有多个功能)
2. 不要忘记解锁互斥锁，必要时使用 `defer` 语句
3. 不要对尚未锁定或者已经解锁的互斥锁解锁
4. 不要再多个函数之间直接传递互斥锁()

 
+ 死锁

Go 语言的运行时系统一旦发现所有的 Goroutine 都处于等待状态，就会抛出一个带有如下信息的 panic

```
fatal error: all goroutines are asleep - deadlock!
```

__注意__: Go 语言运行时系统自行抛出的 `panic` 都属于致命错误，都是无法被回恢复的，调用 `recvoer` 函数对他们不起任何作用

```go
package main

import (
	"fmt"
)

func main() {
	signal := make(chan struct{})

	defer func() {
		// Go 语言运行时系统自行抛出的panic，例如 deadlock 是无法被恢复的
		if p := recover(); p != nil {
			fmt.Printf("Panic: %v\n", p)
		}
	}()

	go func() {
		<-signal
	}()

	<-signal
}

// Out
// fatal error: all goroutines are asleep - deadlock!
// 
// goroutine 1 [chan receive]:
// main.main()
//         /Users/michaeltsui/Github/Golang/geektime/Golang_Puzzlers/src/puzzlers/article22/a1/main.go:21 +0x99
// 
// goroutine 4 [chan receive]:
// main.main.func2(0xc0000180c0)
//         /Users/michaeltsui/Github/Golang/geektime/Golang_Puzzlers/src/puzzlers/article22/a1/main.go:18 +0x34
// created by main.main
//         /Users/michaeltsui/Github/Golang/geektime/Golang_Puzzlers/src/puzzlers/article22/a1/main.go:17 +0x82
// exit status 2
```

+ 重复解锁
 
解锁未锁定的互斥锁也会导致 `panic`，且是无法恢复的

+ 不要在函数之间传递

`sync.Mutex`是一个结构体值类型，传递会导致副本产生。且原值和副本之间是独立的，是不同的互斥锁。
