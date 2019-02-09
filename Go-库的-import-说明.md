+  `package xxx`中`xxx`指的是其他地方访问包里程序实体时使用的名字。
+  代码库的文件路径是其他地方`import`时使用的名字

https://github.com/bwangelme/Golang_Puzzlers/blob/dev/src/puzzlers/article3/q2/demo5.go

例如这个例子，import 使用的名字是 `puzzlers/article3/q2/libiary` ， 代码中访问程序实体使用的名字是 `lib.Hello(name)`