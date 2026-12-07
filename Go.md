# Go 语法笔记（初学者版）

每章结构：**怎么理解 → 带注释的代码 → 小技巧 / 常见坑**。
最后一章是"巧妙组合"，都是能直接运行的完整小程序。

> 手机阅读提示：代码里 `// →` 后面是运行结果。

## 目录

1. 开始之前
2. 程序结构
3. 变量与常量
4. 基本类型
5. 运算符
6. 流程控制
7. 函数
8. 数组、切片、map
9. 结构体与方法
10. 接口
11. 指针
12. 错误处理
13. 并发
14. 泛型
15. 常用命令
16. 巧妙组合（重点）

---

## 1. 开始之前

Go 是**编译型**语言：先编译成可执行文件再运行，
特点是简单、快、并发好写。

第一次运行：

```bash
mkdir demo
cd demo
go mod init demo     # 创建项目（生成 go.mod）
# 新建 main.go，写入下面的代码
go run main.go       # 编译并运行
```

Go 的几个"性格"，先心里有数：

- 规矩多：未使用的变量、导入的包会**报错**
- 格式统一：`go fmt` 一键整理，不争论风格
- 没有 `while`，只有 `for`
- 没有异常，用返回值 `error` 处理错误

## 2. 程序结构

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, Go")
}
// → Hello, Go
```

逐行解释：

- `package main`：每个文件开头声明所属的包。
  `main` 包表示"这是可执行程序"。
- `import "fmt"`：导入标准库的格式化输出包。
- `func main()`：程序入口，运行时从这里开始。

导入多个包：

```go
import (
    "fmt"
    "strings"
)
```

**大小写规则**（很重要）：

- 首字母**大写** → 包外可用（公开）
- 首字母**小写** → 仅包内可用（私有）

```go
strings.ToUpper("a")   // ToUpper 大写：可调用
// strings.toUpper     // 小写：外面访问不到
```

## 3. 变量与常量

### 三种声明方式

```go
var a int = 10     // 完整写法
var b = "hi"       // 省略类型，自动推断
c := 3.14          // 短声明，最常用
```

`:=` 只能在**函数内部**用。

```go
var x, y int = 1, 2     // 同时声明多个
m, n := "a", true       // 类型可以不同
a, b := 1, 2
a, b = b, a             // 交换，不需要临时变量
```

### 零值：不赋值也有默认值

| 类型 | 零值 |
|---|---|
| 数字 | `0` |
| 字符串 | `""` |
| 布尔 | `false` |
| 指针、切片、map、函数 | `nil` |

```go
var n int       // 0
var s string    // ""
fmt.Println(n, s == "")
// → 0 true
```

### 未使用的变量会报错

```go
func main() {
    x := 5      // 编译错误：declared and not used
}
```

确实不需要的值用 `_` 丢掉：

```go
_, err := doSomething()
```

### 常量与 iota

```go
const Pi = 3.14159
const (
    A = 1
    B = 2
)
```

`iota` 在 `const` 块里自动递增，用来写"枚举"：

```go
const (
    Sun = iota  // 0
    Mon         // 1  省略时沿用上一行的写法
    Tue         // 2
)

const (
    _  = iota
    KB = 1 << (10 * iota)  // 1<<10 = 1024
    MB                     // 1<<20
)
```

## 4. 基本类型

```go
int  int8  int16  int32  int64
uint uint8 uint16 uint32 uint64
float32  float64      // 小数通常用 float64
bool
string
byte    // 就是 uint8，表示一个字节
rune    // 就是 int32，表示一个 Unicode 字符
```

日常：整数用 `int`，小数用 `float64`。

### 类型转换必须显式

Go **不会**自动转换类型，哪怕 int 和 int64 也不行：

```go
var a int = 3
var b float64 = 1.5
// c := a + b           // 编译错误
c := float64(a) + b     // → 4.5

f := 3.9
i := int(f)             // → 3  直接丢掉小数
```

字符串和数字互转用 `strconv`：

```go
import "strconv"

s := strconv.Itoa(42)           // 42 → "42"
n, err := strconv.Atoi("42")    // "42" → 42
if err != nil {
    // 转换失败，比如 "abc"
}
```

### 字符串

字符串**不可变**，底层是字节序列（UTF-8）。

```go
s := "你好, Go"
fmt.Println(len(s))             // → 10  字节数！
fmt.Println(len([]rune(s)))     // → 6   字符数
```

中文一个字占 3 个字节，所以：

- 想按**字节**处理 → 直接用 `s[i]`
- 想按**字符**处理 → 先转 `[]rune`，
  或用 `for range`

```go
for i, ch := range "你好" {
    fmt.Println(i, string(ch))
}
// → 0 你
// → 3 好      下标是字节位置，每次+3
```

多行原始字符串（反引号，不转义）：

```go
path := `C:\new\table`
text := `第一行
第二行`
```

拼接大量字符串用 `strings.Builder`（更快）：

```go
var sb strings.Builder
for i := 0; i < 3; i++ {
    sb.WriteString("ab")
}
fmt.Println(sb.String())
// → ababab
```

### 格式化输出

```go
name, age := "Tom", 20
fmt.Println("你好", name)           // 自动加空格并换行
fmt.Printf("%s 今年 %d 岁\n", name, age)
s := fmt.Sprintf("%.2f", 3.14159)   // 返回字符串 "3.14"
```

常用占位符：

```go
%s   字符串       %d   整数
%f   小数         %.2f 保留2位
%v   通用（默认格式）
%+v  结构体带字段名
%T   打印类型     %q   带引号字符串
```

## 5. 运算符

```go
7 + 2    // → 9
7 - 2    // → 5
7 * 2    // → 14
7 / 2    // → 3    整数相除，丢掉小数！
7 % 2    // → 1    取余
7.0 / 2  // → 3.5  有小数才得小数
```

```go
==  !=  <  >  <=  >=     // 比较
&&  ||  !                // 且 或 非
&  |  ^  <<  >>          // 位运算
+=  -=  *=  /=  %=       // 复合赋值
```

`++` 和 `--` 只能当**语句**，不能当表达式：

```go
n := 1
n++             // 可以
// m := n++     // 错误
```

`&&` 和 `||` 有短路：左边已能决定结果，右边不再执行。

```go
if p != nil && p.Age > 18 {
    // p 为 nil 时不会执行右边，不会崩溃
}
```

## 6. 流程控制

### if

条件**不用括号**，大括号**必须有**，且 `{` 必须在同一行。

```go
if score >= 90 {
    fmt.Println("优")
} else if score >= 60 {
    fmt.Println("及格")
} else {
    fmt.Println("不及格")
}
```

if 可以带一个"初始化语句"，变量只在 if 内有效：

```go
if n, err := strconv.Atoi("12"); err == nil {
    fmt.Println(n)       // 成功才进来
}
// 这里访问不到 n、err
```

这是 Go 里非常常见的写法。

### for：唯一的循环

**写法 1：经典三段式**

```go
for i := 0; i < 3; i++ {
    fmt.Println(i)
}
// → 0 1 2
```

**写法 2：只有条件（相当于 while）**

```go
n := 1
for n < 100 {
    n *= 2
}
fmt.Println(n)   // → 128
```

**写法 3：无限循环**

```go
for {
    // 一直跑，用 break 跳出
    break
}
```

**写法 4：range 遍历**

```go
for i, v := range []string{"a", "b"} {
    fmt.Println(i, v)    // 0 a / 1 b
}

for _, v := range nums {  // 不要下标
}
for i := range nums {     // 只要下标
}

for i := range 3 {        // Go 1.22+：0 1 2
    fmt.Println(i)
}
```

`break` 结束整个循环，`continue` 跳过本次。

跳出多层循环用**标签**：

```go
outer:
for i := 0; i < 3; i++ {
    for j := 0; j < 3; j++ {
        if i*j == 2 {
            break outer     // 直接跳出外层
        }
    }
}
```

### switch

和 C 不同：**默认不穿透**，不用写 `break`。

```go
switch day {
case 6, 7:              // 多个值用逗号
    fmt.Println("周末")
case 1:
    fmt.Println("周一")
default:                // 都不匹配
    fmt.Println("工作日")
}
```

没有表达式的 switch，当作更整齐的 if-else：

```go
switch {
case score >= 90:
    fmt.Println("优")
case score >= 60:
    fmt.Println("及格")
default:
    fmt.Println("不及格")
}
```

`fallthrough` 强制继续执行下一个 case：

```go
switch 1 {
case 1:
    fmt.Println("一")
    fallthrough
case 2:
    fmt.Println("二")
}
// → 一
// → 二
```

类型 switch（判断接口里装的是什么）：

```go
var x any = 3.14
switch v := x.(type) {
case int:
    fmt.Println("整数", v)
case string:
    fmt.Println("字符串", v)
case float64:
    fmt.Println("小数", v)
}
// → 小数 3.14
```

## 7. 函数

### 基本写法

```go
func add(a int, b int) int {
    return a + b
}

func add2(a, b int) int {   // 同类型参数可合并
    return a + b
}
```

类型写在**名字后面**：`a int`。

### 多个返回值（Go 特色）

```go
func divide(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("除数不能为 0")
    }
    return a / b, nil
}

res, err := divide(6, 3)
if err != nil {
    fmt.Println("出错:", err)
    return
}
fmt.Println(res)    // → 2
```

惯例：**error 放最后一个返回值**，
没出错时返回 `nil`。

### 命名返回值

```go
func stat(a, b int) (sum, diff int) {
    sum = a + b
    diff = a - b
    return              // 自动返回 sum, diff
}
```

### 可变参数

```go
func total(nums ...int) int {   // nums 是 []int
    s := 0
    for _, n := range nums {
        s += n
    }
    return s
}

total(1, 2, 3)              // → 6
total([]int{4, 5}...)       // 切片后加 ... 展开
```

### 函数是值

函数可以赋给变量、当参数、当返回值：

```go
double := func(x int) int {   // 匿名函数
    return x * 2
}
fmt.Println(double(4))        // → 8

func apply(f func(int) int, x int) int {
    return f(x)
}
apply(double, 5)              // → 10
```

### 闭包：函数记住外面的变量

```go
func counter() func() int {
    n := 0                  // 被内部函数"带走"
    return func() int {
        n++
        return n
    }
}

c := counter()
fmt.Println(c(), c(), c())
// → 1 2 3
```

每次调用 `counter()` 都得到**独立**的 `n`。

### defer：延迟到函数结束时执行

```go
func read() {
    f, _ := os.Open("a.txt")
    defer f.Close()     // 函数返回前一定执行
    // ... 中间有多个 return 也不用担心忘记关
}
```

多个 defer 按**后进先出**顺序：

```go
for i := 1; i <= 3; i++ {
    defer fmt.Println(i)
}
// 函数结束时依次输出：3 2 1
```

> `defer` 的参数在**声明时**就已确定。

## 8. 数组、切片、map

### 数组：长度固定（很少直接用）

```go
var arr [3]int              // [0 0 0]
arr2 := [3]int{1, 2, 3}
arr3 := [...]int{1, 2, 3}   // 自动数长度
```

数组是**值**：赋值会整个复制。

### 切片：日常用这个

切片是"看数组的一扇窗"，内部三样东西：
**指针（指向哪）+ 长度 + 容量**。

```go
s := []int{1, 2, 3}         // 字面量
s = append(s, 4, 5)         // 追加，必须接收返回值！
fmt.Println(s, len(s))
// → [1 2 3 4 5] 5

t := make([]int, 3, 10)     // 长度3，容量10
// → [0 0 0]
```

`append` 可能换新数组，所以一定写 `s = append(s, ...)`。

切片截取（左闭右开，和 Python 一样）：

```go
a := []int{0, 1, 2, 3, 4}
a[1:3]      // → [1 2]
a[:2]       // → [0 1]
a[2:]       // → [2 3 4]
```

**大坑：截取出来的切片和原切片共享数据**

```go
a := []int{1, 2, 3}
b := a[:2]
b[0] = 99
fmt.Println(a)
// → [99 2 3]   a 也被改了！
```

需要独立副本：

```go
c := make([]int, len(a))
copy(c, a)          // 复制到 c
```

删除第 i 个元素：

```go
s = append(s[:i], s[i+1:]...)
```

二维切片：

```go
grid := [][]int{
    {1, 2},
    {3, 4},
}
fmt.Println(grid[1][0])     // → 3
```

nil 切片可以直接 append：

```go
var s []int         // nil
s = append(s, 1)    // 没问题
// → [1]
```

### map：键值对

```go
m := map[string]int{
    "a": 1,
    "b": 2,
}
m2 := make(map[string]int)      // 空 map

m["c"] = 3              // 新增或修改
fmt.Println(m["a"])     // → 1
fmt.Println(m["zzz"])   // → 0  不存在返回零值
delete(m, "a")          // 删除
fmt.Println(len(m))     // → 2
```

不存在和值就是 0 怎么区分？用 **comma ok**：

```go
v, ok := m["zzz"]
if !ok {
    fmt.Println("键不存在")
}
```

遍历（**顺序随机**，每次可能不同）：

```go
for k, v := range m {
    fmt.Println(k, v)
}
```

> 坑：nil map 可以读，但**写会 panic**。
> 必须先 `make` 或用字面量创建。

## 9. 结构体与方法

结构体：把相关数据打包成一个新类型。

```go
type User struct {
    Name string
    Age  int
}

u1 := User{Name: "Tom", Age: 20}    // 推荐：写字段名
u2 := User{"Amy", 18}               // 按顺序
var u3 User                         // 零值 {"" 0}

u1.Age = 21                         // 用 . 访问
fmt.Printf("%+v\n", u1)
// → {Name:Tom Age:21}
```

### 方法：属于某个类型的函数

在 `func` 和函数名之间加"接收者"：

```go
// 值接收者：拿到的是副本，改不了原值
func (u User) Hello() string {
    return "我是" + u.Name
}

// 指针接收者：拿到的是地址，能修改原值
func (u *User) Birthday() {
    u.Age++
}

u := User{"Tom", 20}
u.Birthday()
fmt.Println(u.Age, u.Hello())
// → 21 我是Tom
```

怎么选？

- 需要**修改**字段 → 指针接收者
- 结构体很大 → 指针接收者（避免复制）
- 同一类型的方法，**统一风格**，最好都用指针

### 组合代替继承

Go 没有继承，用"嵌入"组合：

```go
type Base struct {
    ID int
}

func (b Base) Show() string {
    return fmt.Sprint("ID=", b.ID)
}

type Admin struct {
    Base        // 嵌入：不写字段名
    Level int
}

a := Admin{Base{1}, 9}
fmt.Println(a.ID)       // → 1  直接访问
fmt.Println(a.Show())   // → ID=1  方法也"提升"上来了
```

### 构造函数惯例

Go 没有构造函数，约定用 `NewXxx`：

```go
func NewUser(name string) *User {
    return &User{Name: name, Age: 18}
}
```

### 结构体标签

给字段加"备注"，常用于 JSON：

```go
type Item struct {
    ID   int    `json:"id"`
    Name string `json:"name"`
}

b, _ := json.Marshal(Item{1, "笔"})
fmt.Println(string(b))
// → {"id":1,"name":"笔"}
```

## 10. 接口

### 怎么理解

接口 = **"会做什么"的约定**，只写方法，不管是谁。

```go
type Shape interface {
    Area() float64
}
```

Go 的接口是**隐式实现**：
只要类型有这些方法，就自动算实现了，
不需要写 `implements`。

```go
type Rect struct{ W, H float64 }
type Circle struct{ R float64 }

func (r Rect) Area() float64   { return r.W * r.H }
func (c Circle) Area() float64 { return 3.14 * c.R * c.R }

shapes := []Shape{Rect{2, 3}, Circle{1}}
for _, s := range shapes {
    fmt.Println(s.Area())
}
// → 6
// → 3.14
```

同一个切片里装不同类型，调用方式统一，这就是**多态**。

### 空接口 any

`any` 能装**任何**值：

```go
var x any = 42
x = "now string"        // 可以换类型
```

取出来要用**类型断言**：

```go
s, ok := x.(string)     // ok 表示断言是否成功
if ok {
    fmt.Println(s)
}
```

### 常见内置接口

```go
// fmt 包里有个接口 Stringer（只有一个方法）：
//   String() string
// 实现了它，就能控制 Println 的显示

func (u User) String() string {
    return "用户:" + u.Name
}
fmt.Println(User{Name: "Tom"})
// → 用户:Tom
```

> 经验：接口要**小**，一两个方法最好。
> 在"使用方"定义接口，而不是在实现方。

## 11. 指针

指针 = **变量的地址**。

```go
x := 10
p := &x         // & 取地址，p 的类型是 *int
fmt.Println(*p) // * 取出地址里的值 → 10
*p = 20         // 通过地址修改
fmt.Println(x)  // → 20
```

为什么需要？Go 传参是**复制**，想让函数修改外面的值就传指针：

```go
func addOne(n int)   { n++ }
func addOnePtr(n *int) { *n++ }

a := 1
addOne(a)
fmt.Println(a)      // → 1   没变
addOnePtr(&a)
fmt.Println(a)      // → 2   变了
```

说明：

- Go 的指针**不能做算术**（比 C 安全）
- 访问结构体字段时，指针会**自动解引用**：
  `p.Name` 等价于 `(*p).Name`
- `nil` 指针解引用会 panic

## 12. 错误处理

Go 不用 try/catch，**错误就是普通的返回值**。

```go
f, err := os.Open("a.txt")
if err != nil {         // Go 里最常见的 3 行
    return err          // 出错就往上返回
}
defer f.Close()
```

创建错误：

```go
err := errors.New("出错了")
err2 := fmt.Errorf("读文件失败: %w", err)
// %w 把原错误"包"在里面，不丢信息
```

判断错误：

```go
errors.Is(err2, err)        // → true  是不是这个错误
var pe *os.PathError
errors.As(err2, &pe)        // 是不是这种类型
```

自定义错误类型：

```go
type MyErr struct{ Code int }

func (e *MyErr) Error() string {
    return fmt.Sprint("错误码 ", e.Code)
}
```

### panic 与 recover

`panic` 表示"程序没法继续了"（如数组越界、nil 指针），
**不是**日常错误处理手段。

```go
func safe() {
    defer func() {
        if r := recover(); r != nil {
            fmt.Println("恢复了:", r)
        }
    }()
    panic("boom")
}
// → 恢复了: boom
```

`recover` 必须放在 `defer` 的函数里才有效。

## 13. 并发

### goroutine：轻量级线程

在函数调用前加 `go`，就在后台跑：

```go
go fmt.Println("异步执行")
```

> `main` 一结束，所有 goroutine 立刻被杀。
> 所以需要等待它们（见下面 WaitGroup）。

### channel：goroutine 之间传数据

> "不要通过共享内存来通信，
> 要通过通信来共享内存。"

```go
ch := make(chan int)    // 无缓冲：收发必须同时到
go func() {
    ch <- 42            // 发送
}()
v := <-ch               // 接收（没数据会等）
fmt.Println(v)          // → 42
```

缓冲 channel：

```go
ch2 := make(chan int, 3)    // 缓冲 3，没满不阻塞
ch2 <- 1
ch2 <- 2
close(ch2)                  // 发送方关闭
for v := range ch2 {        // 收完自动结束
    fmt.Println(v)          // → 1 2
}
```

规则：**只有发送方关闭**，不要重复关闭。

### WaitGroup：等一批 goroutine 做完

```go
var wg sync.WaitGroup
for i := 1; i <= 3; i++ {
    wg.Add(1)               // 计数 +1
    go func() {
        defer wg.Done()     // 完成时 -1
        fmt.Println("任务", i)
    }()
}
wg.Wait()                   // 等计数归零
```

### Mutex：保护共享变量

多个 goroutine 同时改同一个变量会出错（数据竞争），
要加锁：

```go
var (
    mu    sync.Mutex
    count int
)

mu.Lock()
count++
mu.Unlock()
```

### select：同时等多个 channel

```go
select {
case v := <-ch1:
    fmt.Println("收到", v)
case <-time.After(time.Second):
    fmt.Println("超时")
default:
    fmt.Println("都没准备好")
}
```

## 14. 泛型（Go 1.18+）

### 为什么需要

没有泛型时，求最大值要为每种类型写一遍。
泛型让**类型也变成参数**。

```go
func Max[T int | float64](a, b T) T {
    if a > b {
        return a
    }
    return b
}

Max(1, 2)       // → 2    T 自动推断为 int
Max(1.5, 0.3)   // → 1.5  T 是 float64
```

`[T int | float64]` 叫**类型约束**，限制 T 能是什么。

常用约束：

- `any`：任何类型
- `comparable`：可以用 `==` 比较
- `cmp.Ordered`：可以排序比较（`<`、`>`）

```go
import "cmp"

func Max2[T cmp.Ordered](a, b T) T {
    if a > b {
        return a
    }
    return b
}
```

泛型类型：

```go
type Stack[T any] struct {
    items []T
}

func (s *Stack[T]) Push(v T) {
    s.items = append(s.items, v)
}

var s Stack[string]
s.Push("a")
```

> 先写具体类型，重复了再改泛型，别一开始就泛型化。

## 15. 常用命令

```bash
go version                  # 查看版本
go mod init example.com/x   # 初始化模块
go mod tidy                 # 整理依赖
go run main.go              # 编译并运行
go build                    # 编译成可执行文件
go test ./...               # 运行所有测试
go fmt ./...                # 格式化代码
go vet ./...                # 检查可疑代码
go get github.com/xx/yy     # 安装依赖
```

---

## 16. 巧妙组合（重点）

每个例子都是完整程序，可直接保存为
`main.go` 后 `go run main.go`。
先自己猜结果，再看 `// →`。

### 1）斐波那契：多重赋值

```go
package main

import "fmt"

func main() {
    a, b := 0, 1
    for i := 0; i < 10; i++ {
        fmt.Print(a, " ")
        a, b = b, a+b
    }
}
// → 0 1 1 2 3 5 8 13 21 34
```

启发：`a, b = b, a+b` 右边先全部算好，
再一起赋值。同样的写法能交换两个变量。

### 2）map 当"集合"：去重保序

```go
package main

import "fmt"

func main() {
    nums := []int{3, 1, 3, 2, 1}
    seen := map[int]struct{}{}  // 空结构体不占内存
    var res []int
    for _, n := range nums {
        if _, ok := seen[n]; !ok {
            seen[n] = struct{}{}
            res = append(res, n)
        }
    }
    fmt.Println(res)
}
// → [3 1 2]
```

启发：Go 没有 set 类型，
用 `map[T]struct{}` 就是最省的集合。

### 3）map 里放函数：用数据代替 switch

```go
package main

import "fmt"

func main() {
    ops := map[string]func(int, int) int{
        "+": func(a, b int) int { return a + b },
        "-": func(a, b int) int { return a - b },
        "*": func(a, b int) int { return a * b },
    }
    for _, op := range []string{"+", "-", "*", "/"} {
        if f, ok := ops[op]; ok {
            fmt.Println(op, f(6, 3))
        } else {
            fmt.Println(op, "不支持")
        }
    }
}
// → + 9
// → - 3
// → * 18
// → / 不支持
```

启发：函数是值，能放进 map；
comma ok 顺便处理了"没有这个运算"。

### 4）切片当栈：括号匹配

```go
package main

import "fmt"

func valid(s string) bool {
    pair := map[rune]rune{')': '(', ']': '[', '}': '{'}
    var stack []rune
    for _, c := range s {
        switch c {
        case '(', '[', '{':
            stack = append(stack, c) // 入栈
        case ')', ']', '}':
            n := len(stack)
            if n == 0 || stack[n-1] != pair[c] {
                return false
            }
            stack = stack[:n-1] // 出栈
        }
    }
    return len(stack) == 0
}

func main() {
    fmt.Println(valid("{[()]}")) // → true
    fmt.Println(valid("{[(])}")) // → false
}
```

启发：`append` 是入栈，`s[:n-1]` 是出栈，
切片天生就是栈，不需要额外的数据结构。

### 5）map + append：一行分组

```go
package main

import "fmt"

func main() {
    words := []string{"go", "is", "fun", "and", "fast"}
    group := map[int][]string{}
    for _, w := range words {
        group[len(w)] = append(group[len(w)], w)
    }
    fmt.Println(group)
}
// → map[2:[go is] 3:[fun and] 4:[fast]]
```

启发：键不存在时 `group[k]` 返回 nil 切片，
而 nil 切片可以直接 `append`——
所以不用先判断键在不在。这就是"**零值可用**"。

### 6）闭包做生成器

```go
package main

import "fmt"

func fibGen() func() int {
    a, b := 0, 1
    return func() int {
        r := a
        a, b = b, a+b
        return r
    }
}

func main() {
    next := fibGen()
    for i := 0; i < 8; i++ {
        fmt.Print(next(), " ")
    }
}
// → 0 1 1 2 3 5 8 13
```

启发：闭包把状态（`a`、`b`）"藏"在函数里，
外面只能通过 `next()` 一步步取值。

### 7）defer 一行计时

```go
package main

import (
    "fmt"
    "time"
)

func timer(name string) func() {
    start := time.Now()
    return func() {
        fmt.Println(name, "耗时", time.Since(start))
    }
}

func work() {
    defer timer("work")() // 注意两对括号
    time.Sleep(50 * time.Millisecond)
}

func main() { work() }
// → work 耗时 50.xxxms
```

启发：`timer("work")` **立刻执行**（记下开始时间），
返回的函数被 `defer` 到最后才调用。
所以第一对括号在进入时执行，第二对在退出时执行。

### 8）函数也能实现接口

```go
package main

import "fmt"

type Handler interface {
    Handle(name string) string
}

type HandlerFunc func(string) string

func (f HandlerFunc) Handle(n string) string {
    return f(n)
}

func run(h Handler) {
    fmt.Println(h.Handle("Tom"))
}

func main() {
    run(HandlerFunc(func(n string) string {
        return "你好, " + n
    }))
}
// → 你好, Tom
```

启发：**任何类型都能有方法**，包括函数类型。
标准库的 `http.HandlerFunc` 就是这个套路：
让一个普通函数变成"接口实现"。

### 9）并发求和：切开、分头算、合并

```go
package main

import "fmt"

func sum(nums []int, ch chan<- int) {
    s := 0
    for _, n := range nums {
        s += n
    }
    ch <- s
}

func main() {
    nums := []int{1, 2, 3, 4, 5, 6, 7, 8}
    ch := make(chan int)
    mid := len(nums) / 2
    go sum(nums[:mid], ch)
    go sum(nums[mid:], ch)
    a, b := <-ch, <-ch
    fmt.Println(a + b)
}
// → 36
```

启发：切片截取不复制数据，所以"切成两半交给两个
goroutine"几乎零成本；channel 负责收结果。

### 10）工人池：3 个工人处理 5 个任务

```go
package main

import "fmt"

func worker(jobs <-chan int, res chan<- int) {
    for j := range jobs { // 任务通道关闭后自动退出
        res <- j * j
    }
}

func main() {
    jobs := make(chan int, 5)
    res := make(chan int, 5)
    for i := 0; i < 3; i++ {
        go worker(jobs, res) // 3 个工人
    }
    for i := 1; i <= 5; i++ {
        jobs <- i
    }
    close(jobs)
    total := 0
    for i := 0; i < 5; i++ {
        total += <-res
    }
    fmt.Println(total)
}
// → 55
```

启发：`1+4+9+16+25 = 55`。
谁先抢到任务谁处理，不用自己调度。
`jobs <-chan int` 表示"只读"，
`res chan<- int` 表示"只写"，编译器帮你防错。

### 11）泛型 Map / Filter

```go
package main

import (
    "fmt"
    "strings"
)

func Map[T, U any](xs []T, f func(T) U) []U {
    out := make([]U, 0, len(xs))
    for _, x := range xs {
        out = append(out, f(x))
    }
    return out
}

func Filter[T any](xs []T, f func(T) bool) []T {
    var out []T
    for _, x := range xs {
        if f(x) {
            out = append(out, x)
        }
    }
    return out
}

func main() {
    nums := []int{1, 2, 3, 4}
    even := Filter(nums, func(n int) bool {
        return n%2 == 0
    })
    fmt.Println(even) // → [2 4]
    bars := Map(nums, func(n int) string {
        return strings.Repeat("*", n)
    })
    fmt.Println(bars) // → [* ** *** ****]
}
```

启发：`Map` 的输入和输出类型可以不同（`T` → `U`），
函数当参数 + 泛型，就能写出 Python 推导式的效果。

### 12）多级排序

```go
package main

import (
    "fmt"
    "sort"
)

type Stu struct {
    Name  string
    Score int
}

func main() {
    s := []Stu{{"Tom", 90}, {"Amy", 95}, {"Bob", 90}}
    sort.Slice(s, func(i, j int) bool {
        if s[i].Score != s[j].Score {
            return s[i].Score > s[j].Score // 分数高在前
        }
        return s[i].Name < s[j].Name // 同分按名字
    })
    fmt.Println(s)
}
// → [{Amy 95} {Bob 90} {Tom 90}]
```

启发：`sort.Slice` 只要你告诉它"i 应该排在 j 前面吗"，
所以多级条件就是：先比主要的，相同再比次要的。

### 13）嵌入 + 接口：不用继承也能多态

```go
package main

import "fmt"

type Animal interface{ Sound() string }

type Base struct{ Name string }

func (b Base) Intro() string { return "我是" + b.Name }

type Dog struct{ Base }
type Cat struct{ Base }

func (Dog) Sound() string { return "汪" }
func (Cat) Sound() string { return "喵" }

func main() {
    zoo := []Animal{
        Dog{Base{"旺财"}},
        Cat{Base{"咪咪"}},
    }
    for _, a := range zoo {
        fmt.Println(a.Sound())
    }
    fmt.Println(Dog{Base{"旺财"}}.Intro())
}
// → 汪
// → 喵
// → 我是旺财
```

启发：**嵌入**负责复用代码（`Intro`），
**接口**负责统一调用（`Sound`），两件事分开做。

### 14）select 超时

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    ch := make(chan string)
    go func() {
        time.Sleep(200 * time.Millisecond)
        ch <- "结果"
    }()

    select {
    case r := <-ch:
        fmt.Println(r)
    case <-time.After(50 * time.Millisecond):
        fmt.Println("超时了")
    }
}
// → 超时了
```

启发：`time.After` 返回一个"到点就有数据"的 channel，
和结果 channel 放进同一个 `select`，
谁先来用谁，超时控制就这么简单。

### 15）杨辉三角：二维切片

```go
package main

import "fmt"

func main() {
    rows := make([][]int, 5)
    for i := range rows {
        rows[i] = make([]int, i+1)
        rows[i][0], rows[i][i] = 1, 1 // 两头是 1
        for j := 1; j < i; j++ {
            rows[i][j] = rows[i-1][j-1] + rows[i-1][j]
        }
        fmt.Println(rows[i])
    }
}
// → [1]
// → [1 1]
// → [1 2 1]
// → [1 3 3 1]
// → [1 4 6 4 1]
```

启发：每行长度不同的"不规则二维数组"，
切片天然支持。

### 16）反转字符串：rune + 双指针

```go
package main

import "fmt"

func reverse(s string) string {
    r := []rune(s) // 按字符，不是字节
    for i, j := 0, len(r)-1; i < j; i, j = i+1, j-1 {
        r[i], r[j] = r[j], r[i]
    }
    return string(r)
}

func main() {
    fmt.Println(reverse("你好Go"))
}
// → oG好你
```

启发：for 里可以同时放**两个变量**，
一个从头、一个从尾，再配合"交换"，
就是经典的双指针写法。

### 小结：这些技巧背后的几个"套路"

1. **零值可用**：nil 切片能 `append`，
   `var wg sync.WaitGroup` 直接就能用
2. **函数是值**：放进 map、当参数、当返回值
3. **切片是窗口**：截取不复制，天然适合栈和分块并发
4. **接口只看方法**：函数类型也能实现接口
5. **channel + goroutine**：并发就是"分头干活，通过管道汇合"
6. **多重赋值**：交换、递推、双指针都靠它
