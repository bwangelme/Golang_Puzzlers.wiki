## For 语句

+ `range`表达式只会在`for`语句开始执行时被求值一次，无论后边有多少次迭代。
+ `range`表达式的求值结果会被 __复制__，也就是说，被迭代的对象是`range`表达式结果值的副本而不是原值。

## Switch 语句

```go
switch switch表达式 {
// case 表达式加下面的语句称为 case 子句
case 表达式列表:  // case 表达式
    pass
case 表达式列表:
    pass
}
```

+ 如果`switch`表达式的结果是无类型的常量(例如`1+3`)，那么这种常量会被自动转换为此种常量默认类型的值。
+ 如果`case`表达式中子表达式的结果是无类型的常量，那么会被自动转换成`switch`表达式的结果类型。如果自动转换类型失败，那么 Switch 语句还是编译不成功

```go
	value2 := [...]int8{0, 1, 2, 3, 4, 5, 6}
	switch value2[4] {
	case 0, 1:
		fmt.Println("0 or 1")
	// puzzlers/article17/q2/demo42.go:22:10: constant 3.6 truncated to integer
	case 2, 3.6:
		fmt.Println("2 or 3")
	case 4, 5, 6:
		fmt.Println("4 or 5 or 6")
	}
```
+ 如果 Switch 语句的表达式中有结果是接口类型，一定要注意其动态值是否可比较，如果不可比较，会引发`panic`
+ `case`表达式的常量子表达式会进行冲突检查，相同常量值不能触发多个`case`，但是换成变量就可以了。接口的类型判断可以将类型视为常量。

```go
package main

import "fmt"

func main() {
	// 示例1。
	value3 := [...]int8{0, 1, 2, 3, 4, 5, 6}
	switch value3[4] { // 这条语句无法编译通过。2和4在多个 case 被触发
	case 0, 1, 2:
		fmt.Println("0 or 1 or 2")
	case 2, 3, 4:
		fmt.Println("2 or 3 or 4")
	case 4, 5, 6:
		fmt.Println("4 or 5 or 6")
	}

	// 示例2。
	value5 := [...]int8{0, 1, 2, 3, 4, 5, 6}
	// 可以触发多个 case 的时候，按顺序触发第一个
	switch value5[2] {
	case value5[0], value5[1], value5[2]:
		fmt.Println("0 or 1 or 2")
	case value5[2], value5[3], value5[4]:
		fmt.Println("2 or 3 or 4")
	case value5[4], value5[5], value5[6]:
		fmt.Println("4 or 5 or26")
	}

	// 示例3。
	value6 := interface{}(byte(127))
	switch t := value6.(type) { // 这条语句无法编译通过。uint8和byte是相同的类型
	case uint8, uint16:
		fmt.Println("uint8 or uint16")
	case byte:
		fmt.Printf("byte")
	default:
		fmt.Printf("unsupported type: %T", t)
	}
}
```

## 类型 switch 

```go
switch t := x.(type) {
// 在相应的 case 被触发的时候，t 已经被转换成对应类型的变量了。
case uint8, uint16:
    pass
}
```