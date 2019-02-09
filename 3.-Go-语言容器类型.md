# Go 语言中的类型

+ 引用类型: 切片类型，字典类型，通道类型，函数类型等
+ 值类型：数组类型，基础数据类型(`int`系, `float`系, `complex`系, `string`, `byte`, `rune`, `bool`等)，结构体类型

# 数组和切片

+ 数组的长度在声明的时候必须给定，数组长度可以认为是类型的一部分。`[1]string`和`[2]string`可以认为是两种类型
+ 切片的长度可以自动地随着其中元素的增长而增长，但不会随着元素数量的减少而减少。
+ 一个切片的容量可以看做是透过切片这个窗口可以看到的底层数组中元素的个数。因为切片代表的窗口只可以向右扩展，无法向左扩展。所以切片的容量是在底层数组上从当前位置向右扩展末尾的元素的个数。

```go
s3 := []int{1, 2, 3, 4, 5, 6, 7, 8}
s4 := s3[3:6]
fmt.Printf("The length of s4: %d\n", len(s4)) // The length of s4: 3
fmt.Printf("The capacity of s4: %d\n", cap(s4))  // The capacity of s4: 5 在底层数组s3上从索引3到末尾，所以 cap 是5
fmt.Printf("The value of s4: %d\n", s4)  // The value of s4: [4 5 6]
```

## 切片扩容

+ 一旦一个切片无法容纳更多的元素，Go 语言就会想办法扩容。但它并不会改变原来的切片，而是会生成一个容量更大的切片，然后将把原有的元素和新元素一并拷贝到新切片中(新切片会使用一个新的底层数组)。在一般的情况下，你可以简单地认为新切片的容量（以下简称新容量）将会是原切片容量（以下简称原容量）的 2 倍。
+ 但是，当原切片的长度（以下简称原长度）大于或等于1024时，Go 语言将会以原容量的1.25倍作为新容量的基准（以下新容量基准）。新容量基准会被调整（不断地与1.25相乘），直到结果不小于原长度与要追加的元素数量之和（以下简称新长度）。最终，新容量往往会比新长度大一些，当然，相等也是可能的。
+ 另外，如果我们一次追加的元素过多，以至于使新长度比原容量的 2 倍还要大，那么新容量就会以新长度为基准。注意，与前面那种情况一样，最终的新容量在很多时候都要比新容量基准更大一些。更多细节可参见runtime包中 slice.go 文件里的growslice及相关函数的具体实现。

# Map

+ 向一个 `nil map` 中 __添加__ 或 __更新__ 元素会导致程序崩溃， __删__ 和 __查__ 操作都不会引起崩溃。

```go
func main() {
	var m map[string]int

	key := "two"
	elem, ok := m["two"]
	fmt.Printf("The element paired with key %q in nil map: %d (%v)\n", key, elem, ok)

	fmt.Printf("The length of nil map: %d\n", len(m))

	fmt.Printf("Delete the key-element pair by key %q...\n", key)
	delete(m, key)

	elem = 2
	fmt.Println("Add a key-element pair to a nil map...")
	m["two"] = elem // 这里会引发panic。
}
```

## 并发安全的 Map

```go
package main

import (
    "fmt"
    "sync"
    "time"
)

func main() {
    var m sync.Map
    m.Store(1, "haha")

    go read(m)
    time.Sleep(time.Second)
    go write(m)
    time.Sleep(2 * time.Second)
    fmt.Println(m)
}

func read(m sync.Map) {
    for {
        m.Load(1)
        time.Sleep(1)
    }
}

func write(m sync.Map) {
    m.Store(1, "write")
    time.Sleep(1)
}
```

以下代码是非并发安全的，会报错 `fatal error: concurrent map read and map write`。可以通过`go run -race xxx` 来进行数据竞争的检测。

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    var m = map[int]string{
        1: "haha",
    }

    go read(m)
    time.Sleep(time.Second)
    go write(m)
    time.Sleep(5 * time.Second)
    fmt.Println(m)
}

func read(m map[int]string) {
    for {
        _ = m[1]
        time.Sleep(1)
    }
}

func write(m map[int]string) {
    for {
        m[1] = "write"
        time.Sleep(1)
    }
}
```