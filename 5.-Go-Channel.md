# Go语言的通道类型

+ 像 nil 通道中写入或者读取都会造成 __永久__ 的阻塞

```go
var ch3 chan int
//ch3 <- 1 // 通道的值为nil，因此这里会造成永久的阻塞！
//<-ch3 // 通道的值为nil，因此这里会造成永久的阻塞！
_ = ch3 // 这样编译器就不会提示未使用的变量错误了
```

+ 通道的 __长度__ 表示其中包含的元素的个数，__容量__ 表示通道初始化时设置的值（`make`的第二个参数）。

## 发送和读取操作

+ 发送操作包括以下两步

  1. 复制元素值
  2. 放置副本到通道内部

+ 接收操作包括以下三步

  1. 复制通道内的元素值
  2. 放置副本到接收方
  3. 删掉原值
  
+ 发送操作在执行的时候，发现空的通道中，正好有等待的接收操作，那么它就会直接把元素复制给接收方。

## 通道的关闭

+ 如果某个通道关闭了，但是其中还有元素。那么接受者还可以接收出值来，且第二个返回值为`true`。所以通过接收操作(`<-`)的第二个返回值来判断通道是否关闭是 __存在延时__ 的。

## 通道使用模式的简单例子

```go
package main

import "fmt"

func main() {
	ch1 := make(chan int)
	// 发送方。
	go func() {
		for i := 0; i < 10; i++ {
			fmt.Printf("Sender: sending element %v...\n", i)
			// 第一个写入的被立刻接收走了，第二个会阻塞，但也会先打印提示信息。
			// 所以打印的结果是这样的:
			// Sender: sending element 0...
			// Sender: sending element 1...
			// Receiver: received an element: 0
			// Receiver: received an element: 1
			// Sender: sending element 2...
			// Sender: sending element 3...
			// Receiver: received an element: 2
			// Receiver: received an element: 3
			// ......
			ch1 <- i
		}
		fmt.Println("Sender: close the channel...")
		close(ch1)
	}()

	// 接收方。
	for {
		elem, ok := <-ch1
		if !ok {
			fmt.Println("Receiver: closed channel")
			break
		}
		fmt.Printf("Receiver: received an element: %v\n", elem)
	}

	fmt.Println("End.")
}
```

## 单向通道

+ 单向通道通常用在函数的参数和返回值声明中，用于约束函数中代码的行为

## Select 语句

`select`中的 case 分支在 __写入/读取的时候不会阻塞__ 的话，那么对应的分支才会执行。

```go
package main

import "fmt"

var channels = [3]chan int{
	nil,
	make(chan int), // make(chan int, 0)，如果写成这种形式，写入的时候不会阻塞，第二个分支对应的代码就会执行
	nil,
}

var numbers = []int{1, 2, 3}

func main() {
	select {
	case getChan(0) <- getNumber(0):
		fmt.Println("The first candidate case is selected.")
	case getChan(1) <- getNumber(1):
		// 因为第二个 channel 的 buf 为0，所以写入值后这个 channel 也是阻塞的，所以这个 case 分支也不会被触发
		fmt.Println("The second candidate case is selected.")
	case getChan(2) <- getNumber(2):
		fmt.Println("The third candidate case is selected")
	default:
		fmt.Println("No candidate case is selected!")
	}
}

func getNumber(i int) int {
	fmt.Printf("numbers[%d]: %d\n", i, numbers[i])
	return numbers[i]
}

func getChan(i int) chan int {
	fmt.Printf("channels[%d]\n", i)
	return channels[i]
}
```