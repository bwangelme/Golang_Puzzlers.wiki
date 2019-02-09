Go语言程序实体
===

## Go 语言类型推断带来的好处

Go 语言的类型推断可以明显提升程序的灵活性，使得代码重构变得更加容易，同时又不会给代码的维护带来额外负担（实际上，它恰恰可以避免散弹式的代码修改），
更不会损失程序的运行效率。

## 变量的重声明

像下面代码中这样，第3行对`n`进行了重声明，重声明的时候， __左边必须有新的变量__ , __重声明的变量必须在同一个代码块中__ , __重声明的变量的类型必须一致__

> 变量重声明其实是一个语法糖，让我们在新旧变量混合的情况下，可以使用 `:=` 的形式赋值。

```go
1 func main() {
2     var n int
3     n, err := io.WriteString(os.Stdout, "Hello, everyone!\n") // 这里对`n`进行了重声明。
4     if err != nil {
5         fmt.Printf("Error: %v\n", err)
6     }
7     fmt.Printf("%d byte(s) were written.\n", n)
8 }
```

## 变量作用域

Go 中的 `import . xxx` 就像 Python 中的 `from xxx import *`，会将`xxx`包中的所有程序实体都导入进来。


## 隐式导入的错误

下面的代码中，将 OS 包中的常量 PathSeparator 重声明了，但是报错不是 `PathSeparator redeclared in this block`，而是 `imported and not used: "os"`

```go
package main

import . "os"
import "fmt"


// # puzzlers/article5/a1
// puzzlers/article5/a1/main.go:3:8: imported and not used: "os"

var PathSeparator = '\\'

func main() {
    fmt.Printf("PathSeparator %s \n", string(PathSeparator))
}
```

## 类型判断

类型断言的时候如果没有加 ok 返回值，那么一旦类型判断失败，程序就会 panic。如下面的代码所示:

```go
// goroutine 1 [running]:
// main.main()
//        /Users/michaeltsui/Github/Golang/geektime/Golang_Puzzlers/src/puzzlers/article6/q1/demo12.go:16 +0x45
// exit status 2
_ = interface{}([]int{2, 4, 5}).([]string)
```

## 打印补码

如果要打印一个整数的补码，如要先转换成无符号整数。例如，`var srcInt = int16(-255)`, `fmt.Printf("%b", srcInt)`将打印出"-11111111"，后者是负数符号再加上`srcInt`的绝对值的补码。而`fmt.Printf("%b", uint16(srcInt))`才会打印出`srcInt`原值的补码"1111111100000001"。

## 声明类型

+ `type MyString = string` 是声明 `MyString` 为 `string` 的别名类型，两者只有名字不同，__其他都相同__ (例如两种类型的值可以进行比较和赋值)。在 Go 的内置类型中，`byte`是`uint8`的别名类型，`rune`是`int32`的别名类型。

```go
package main

import (
	"fmt"
	"strconv"
)

type MyString = string

func Print(s ...string) {
	fmt.Println(s)
	// [b b true]
}

func main() {
	var m MyString = "a"
	var s string = "b"
	
	m = s
	Print(m, s, strconv.FormatBool(m == s))
}
```

+ `type MyString string` 是声明了一种新的叫做 `MyString` 的类型。我们也可以把这种方式称作类型的再定义。`string`可以称作`MyString`类型的 __潜在类型__ 。如果两个类型的 __潜在类型__ 相同，那么这两个类型的值可以通过 __类型表达式__ 进行转换。
+ 潜在类型相同的集合类型值是不能转换的，例如下面代码中，`[]MyString`类型无法转换成`[]string`类型

```go
package main

import (
	"fmt"
)

type MyString string

func main() {
	var b = []MyString{"c", "d"}
	
	// prog.go:13:15: cannot convert b (type []MyString) to type []string
	c := []string(b)
	fmt.Println(c)
}
```

## Unicode 展示

Unicode 码点有两种写法：`\u1234` 或 `\U0010FFFF`。`unicode.MaxRune` 定义了最大的 Unicode 码点。`%U`输出控制符可以展示一个 rune 码点。

字符串存储成`[]byte`类型和`[]rune`类型，其存储的数据是不同的。

例如汉字“你好”，其码点是`\u4F60 \u597d`。将其按照 UTF-8 编码得到的结果是 `\xe4bda0 \xe5a5bd`。所以“你好“这两个汉字在`[]byte`中存储的数据为 utf-8 编码`\xe4bda0 \xe5a5bd`。而在`[]rune`中存储的数据为 Unicode 码点`\u4F60 \u597d`。

> Tips: 将 Unicode 码点编码成 utf-8 编码，可以使用 Go 的`unicode/utf8` 标准库。

```go
package main

import (
	"fmt"
	"unicode/utf8"
)

func main() {
	r := '\u597d'
	buf := make([]byte, 3)

	n := utf8.EncodeRune(buf, r)

	fmt.Printf("%x\n", buf)
	fmt.Println(n)
}
```

### 参考链接

+ [字体编辑用中日韩汉字Unicode编码表](http://www.chi2ko.com/tool/CJK.htm)
+ [字符编码笔记：ASCII，Unicode 和 UTF-8 @ ruanyifeng](http://www.ruanyifeng.com/blog/2007/10/ascii_unicode_and_utf-8.html)