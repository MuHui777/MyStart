# Go 语法笔记

基础语法 + 简单复合语法。代码行已尽量缩短，方便手机查看。

## 目录

1. 程序结构
2. 变量与常量
3. 基本类型
4. 运算符
5. 流程控制
6. 函数
7. 数组、切片、map
8. 结构体与方法
9. 接口
10. 指针
11. 错误处理
12. 并发
13. 泛型
14. 常用命令

---

## 1. 程序结构

```go
package main

import (
    "fmt"
    "strings"
)

func main() {
    fmt.Println("Hello, Go")
    fmt.Println(strings.ToUpper("go"))
}
```

- 每个文件以 `package` 开头
- 可执行程序入口是 `main` 包的 `main` 函数
- 导入了但没用的包会编译报错
- 首字母大写：对外可见；小写：包内可见

## 2. 变量与常量

```go
var a int = 10
var b = "hi"       // 类型推断
c := 3.14          // 短声明，仅函数内
var x, y int = 1, 2
m, n := "a", true

const Pi = 3.14159
const (
    A = 1
    B = 2
)
```

iota 枚举：

```go
const (
    Mon = iota   // 0
    Tue          // 1
    Wed          // 2
)
```

零值：数字 `0`，字符串 `""`，布尔 `false`，指针/切片/map 为 `nil`。

## 3. 基本类型

```go
int  int8  int16  int32  int64
uint uint8 uint16 uint32 uint64
float32  float64
bool
string
byte   // uint8 别名
rune   // int32 别名，Unicode 字符
```

类型转换必须显式：

```go
f := 3.7
i := int(f)          // 3
s := strconv.Itoa(42)    // "42"
n, err := strconv.Atoi("42")
```

字符串：

```go
s := "你好, Go"
len(s)            // 字节数
len([]rune(s))    // 字符数
s[0:3]            // 切片（按字节）
s1 + s2           // 拼接
`多行
原始字符串`
```

## 4. 运算符

```go
+  -  *  /  %
++ --            // 只能作语句
== != < > <= >=
&& || !
& | ^ << >>
+= -= *= /= %=
```

## 5. 流程控制

### if

```go
if x > 0 {
    // ...
} else if x == 0 {
    // ...
} else {
    // ...
}

if v, ok := m["k"]; ok {
    fmt.Println(v)
}
```

### for（唯一的循环）

```go
for i := 0; i < 5; i++ {
}

for x < 100 {      // 类似 while
    x *= 2
}

for {              // 死循环
    break
}

for i, v := range []int{1, 2} {
    fmt.Println(i, v)
}

for k, v := range map[string]int{} {
}

for i := range 3 {   // Go 1.22+
}
```

`break` 跳出，`continue` 跳过本次。

### switch

```go
switch day {
case 1, 7:
    fmt.Println("周末")
case 2:
    fmt.Println("周二")
    fallthrough     // 继续执行下一个
default:
    fmt.Println("其他")
}

switch {            // 无表达式
case x > 10:
case x > 5:
}
```

- 默认不需要 `break`
- 类型分支：

```go
switch v := i.(type) {
case int:
    fmt.Println("int", v)
case string:
    fmt.Println("string", v)
}
```

## 6. 函数

```go
func add(a, b int) int {
    return a + b
}

// 多返回值
func div(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("除零")
    }
    return a / b, nil
}

// 命名返回值
func f() (sum int) {
    sum = 10
    return
}

// 可变参数
func total(nums ...int) int {
    s := 0
    for _, n := range nums {
        s += n
    }
    return s
}
total(1, 2, 3)
total([]int{1, 2}...)
```

### 函数是值，可作为参数

```go
func apply(f func(int) int, x int) int {
    return f(x)
}

double := func(x int) int {
    return x * 2
}
apply(double, 5)
```

### 闭包

```go
func counter() func() int {
    n := 0
    return func() int {
        n++
        return n
    }
}
c := counter()
c()  // 1
c()  // 2
```

### defer

```go
func read() {
    f, _ := os.Open("a.txt")
    defer f.Close()   // 函数返回前执行
    // ...
}
```

- 多个 `defer` 按后进先出执行

## 7. 数组、切片、map

### 数组（长度固定）

```go
var arr [3]int
arr2 := [3]int{1, 2, 3}
arr3 := [...]int{1, 2, 3}
```

### 切片（常用）

```go
s := []int{1, 2, 3}
s = append(s, 4, 5)
s2 := make([]int, 3, 10) // 长度3 容量10

s[1:3]      // [2 3]
s[:2]       // 前2个
s[2:]       // 从下标2开始
len(s)
cap(s)

copy(dst, src)

// 删除下标 i
s = append(s[:i], s[i+1:]...)
```

二维切片：

```go
grid := [][]int{
    {1, 2},
    {3, 4},
}
grid[1][0]  // 3
```

### map

```go
m := map[string]int{
    "a": 1,
    "b": 2,
}
m2 := make(map[string]int)

m["c"] = 3
v := m["a"]
v, ok := m["x"]    // ok 判断存在
delete(m, "a")
len(m)

for k, v := range m {
}
```

- map 遍历顺序不固定

## 8. 结构体与方法

```go
type User struct {
    Name string
    Age  int
}

u := User{Name: "Tom", Age: 20}
u2 := User{"Amy", 18}
u.Age = 21
p := &u
p.Age = 22        // 自动解引用
```

### 方法

```go
// 值接收者：不改原值
func (u User) Hello() string {
    return "Hi, " + u.Name
}

// 指针接收者：可修改原值
func (u *User) Birthday() {
    u.Age++
}
```

### 嵌套与组合

```go
type Base struct {
    ID int
}
type Admin struct {
    Base          // 匿名嵌入
    Level int
}
a := Admin{Base{1}, 9}
a.ID              // 直接访问
```

### 构造函数惯例

```go
func NewUser(name string) *User {
    return &User{Name: name}
}
```

### 结构体标签

```go
type Item struct {
    ID   int    `json:"id"`
    Name string `json:"name"`
}
```

## 9. 接口

```go
type Shape interface {
    Area() float64
}

type Rect struct{ W, H float64 }

func (r Rect) Area() float64 {
    return r.W * r.H
}

var s Shape = Rect{2, 3}
s.Area()
```

- 不需要显式声明实现，方法齐全即实现
- 空接口 `any` 可接收任意类型

类型断言：

```go
var x any = "hi"
s, ok := x.(string)
```

## 10. 指针

```go
x := 10
p := &x       // 取地址
*p = 20       // 解引用修改
fmt.Println(x) // 20

p2 := new(int) // 指向 0 的指针
```

- Go 没有指针运算

## 11. 错误处理

```go
f, err := os.Open("a.txt")
if err != nil {
    return err
}
defer f.Close()
```

自定义与包装：

```go
err := errors.New("出错了")
err2 := fmt.Errorf("读取失败: %w", err)

errors.Is(err2, err)       // true
var pe *os.PathError
errors.As(err2, &pe)
```

panic / recover：

```go
func safe() {
    defer func() {
        if r := recover(); r != nil {
            fmt.Println("恢复:", r)
        }
    }()
    panic("boom")
}
```

## 12. 并发

### goroutine

```go
go func() {
    fmt.Println("异步")
}()
```

### channel

```go
ch := make(chan int)       // 无缓冲
ch2 := make(chan int, 3)   // 有缓冲

go func() { ch <- 42 }()
v := <-ch

close(ch)
for v := range ch2 {
}
```

### select

```go
select {
case v := <-ch1:
    fmt.Println(v)
case ch2 <- 1:
case <-time.After(time.Second):
    fmt.Println("超时")
default:
}
```

### WaitGroup 与互斥锁

```go
var wg sync.WaitGroup
for i := 0; i < 3; i++ {
    wg.Add(1)
    go func() {
        defer wg.Done()
        fmt.Println(i)
    }()
}
wg.Wait()

var mu sync.Mutex
mu.Lock()
count++
mu.Unlock()
```

## 13. 泛型（Go 1.18+）

```go
func Max[T int | float64](a, b T) T {
    if a > b {
        return a
    }
    return b
}
Max(1, 2)
Max(1.5, 0.3)

type Stack[T any] struct {
    items []T
}
func (s *Stack[T]) Push(v T) {
    s.items = append(s.items, v)
}
```

常用约束：`any`、`comparable`。

## 14. 常用命令

```bash
go version
go mod init example.com/demo
go mod tidy
go run main.go
go build
go test ./...
go fmt ./...
go vet ./...
go get github.com/xx/yy
```

## 综合示例

统计单词出现次数：

```go
package main

import (
    "fmt"
    "sort"
    "strings"
)

func main() {
    text := "go is fun go is fast"
    count := map[string]int{}
    for _, w := range strings.Fields(text) {
        count[w]++
    }

    keys := make([]string, 0, len(count))
    for k := range count {
        keys = append(keys, k)
    }
    sort.Strings(keys)

    for _, k := range keys {
        fmt.Printf("%s: %d\n", k, count[k])
    }
}
```
