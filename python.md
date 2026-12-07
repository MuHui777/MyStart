# Python 语法笔记（初学者版）

每章结构：**怎么理解 → 带注释的代码 → 小技巧 / 常见坑**。
最后一章是"巧妙组合"，用最简单的语法拼出漂亮的写法。

> 手机阅读提示：代码里 `# →` 后面是运行结果。

## 目录

1. 开始之前
2. 变量与基础
3. 数据类型
4. 运算符
5. 字符串
6. 流程控制
7. 列表、元组、字典、集合
8. 推导式
9. 函数
10. 类与对象
11. 异常处理
12. 文件操作
13. 模块与包
14. 生成器与装饰器
15. 上下文管理器
16. 类型注解与 dataclass
17. 常用命令
18. 巧妙组合（重点）

---

## 1. 开始之前

Python 是**解释型**语言：写完直接运行，不用编译。

两种运行方式：

```bash
python hello.py     # 运行文件
python              # 进入交互模式
```

交互模式里每输入一行立刻看到结果，
适合边学边试：

```python
>>> 1 + 1
2
>>> "ab" * 3
'ababab'
```

最小程序：

```python
print("Hello, Python")
# → Hello, Python
```

`print` 是内置函数，作用是把内容显示出来。

## 2. 变量与基础

### 怎么理解变量

变量不是"盒子"，更像**贴在数据上的标签**。
`a = 10` 的意思是：把名字 `a` 贴到数据 `10` 上。

```python
name = "Tom"        # 贴标签 name
age = 20            # 贴标签 age
age = 21            # 把 age 换贴到 21
```

一个数据可以有多个标签：

```python
a = [1, 2]
b = a               # b 和 a 指向同一个列表
b.append(3)
print(a)
# → [1, 2, 3]  a 也变了！
```

想要独立的副本用 `.copy()`：

```python
b = a.copy()
```

### 命名规则

```python
user_name = "ok"    # 推荐：小写 + 下划线
_temp = 1           # 下划线开头：约定为"内部用"
MAX_SIZE = 100      # 全大写：约定为常量
# 1abc = 1          # 错：不能数字开头
# class = 1         # 错：不能用关键字
```

### 注释

```python
# 单行注释

"""
三引号字符串，
常用来写函数说明
"""
```

### 缩进就是语法

Python 用**缩进**表示"属于谁"，
同一层必须对齐（统一用 4 个空格）。

```python
if True:
    print("缩进了，属于 if")
print("没缩进，不属于 if")
```

### 同时赋值

```python
a, b = 1, 2         # 一次赋两个
a, b = b, a         # 交换，不需要临时变量
x = y = 0           # 都贴到 0 上
```

### 输入

```python
text = input("请输入: ")
# input 的结果永远是字符串 str
n = int(text)       # 要数字就转换
```

### 查看类型

```python
type(10)            # → <class 'int'>
isinstance(10, int) # → True
```

## 3. 数据类型

| 类型 | 例子 | 说明 |
|---|---|---|
| int | `10` | 整数，没有大小限制 |
| float | `3.14` | 小数 |
| str | `"hi"` | 字符串 |
| bool | `True` | 真/假 |
| None | `None` | 表示"什么都没有" |

```python
2 ** 100            # int 不会溢出
# → 1267650600228229401496703205376
0.1 + 0.2           # → 0.30000000000000004
```

浮点数有精度误差（所有语言都一样），
比较小数用 `round(x, 2)` 或 `math.isclose`。

### 类型转换

```python
int("42")           # → 42
int(3.9)            # → 3  直接丢掉小数
float("3.5")        # → 3.5
str(100)            # → "100"
list("abc")         # → ['a', 'b', 'c']
```

转换不了会报错：

```python
int("abc")          # ValueError
```

### 真值：什么算"假"

放进 `if` 时，下面这些都当 `False`：

```python
0   0.0   ""   []   {}   ()   set()   None   False
```

其余都是真。所以可以这样写：

```python
items = []
if not items:       # 比 len(items) == 0 简洁
    print("空的")
```

### 可变与不可变（重要）

- **不可变**：int, float, str, tuple, bool
  修改会得到新对象，原对象不变。
- **可变**：list, dict, set
  可以原地修改。

```python
s = "abc"
# s[0] = "x"        # 错！字符串不能改
s = "x" + s[1:]     # 只能造新的
```

这决定了"函数里改参数，外面会不会变"：
列表会变，字符串/数字不会。

## 4. 运算符

```python
7 + 2       # → 9
7 - 2       # → 5
7 * 2       # → 14
7 / 2       # → 3.5   除法永远得小数
7 // 2      # → 3     整除（向下取整）
7 % 2       # → 1     取余
2 ** 10     # → 1024  乘方
-7 // 2     # → -4    注意：向下取整
```

比较与逻辑：

```python
3 == 3      # → True   相等
3 != 4      # → True   不等
1 < 5 < 10  # → True   可以连着写！
True and False   # → False
True or False    # → True
not True         # → False
```

`and` / `or` 有"短路"特性：

```python
x = None
x or "默认值"       # → "默认值"
# x 为假，就取后面的值
0 or [] or "a"      # → "a"  取第一个真值
```

成员与身份：

```python
2 in [1, 2, 3]      # → True
"a" in "cat"        # → True
5 not in [1, 2]     # → True
a is None           # 判断是不是同一个对象
```

> 判断 `None` 用 `is`，判断相等用 `==`。

复合赋值：

```python
n = 5
n += 2      # n = n + 2 → 7
n *= 3      # → 21
n //= 4     # → 5
```

海象运算符 `:=`（3.8+）：边赋值边使用。

```python
if (n := len("hello")) > 3:
    print(n)
# → 5
```

## 5. 字符串

### 索引与切片

```
 H   e   l   l   o
 0   1   2   3   4     正向下标
-5  -4  -3  -2  -1     反向下标
```

```python
s = "Hello"
s[0]        # → 'H'  第一个
s[-1]       # → 'o'  最后一个
s[1:3]      # → 'el' 从1取到3之前
```

切片规则 `[开始:结束:步长]`：
**包含开始，不含结束**（左闭右开）。

```python
s[:2]       # → 'He'    省略开始=从头
s[2:]       # → 'llo'   省略结束=到尾
s[::2]      # → 'Hlo'   每隔一个取一个
s[::-1]     # → 'olleH' 步长-1 = 反转
```

### 基本操作

```python
len("你好")         # → 2   长度
"ab" + "cd"         # → 'abcd'
"ab" * 3            # → 'ababab'
"a" < "b"           # → True  按字典序
```

### f-string：把变量嵌进字符串

字符串前加 `f`，用 `{}` 放变量或表达式。

```python
name, n = "Tom", 3.14159
f"你好, {name}"         # → '你好, Tom'
f"{1 + 2}"              # → '3'  可以放表达式
f"{n:.2f}"              # → '3.14' 保留2位小数
f"{42:05d}"             # → '00042' 补零到5位
f"{1000000:,}"          # → '1,000,000'
f"{0.256:.1%}"          # → '25.6%'
f"{name:>6}"            # → '   Tom' 右对齐
f"{name!r}"             # → "'Tom'" 调试用
f"{name=}"              # → "name='Tom'" 3.8+
```

### 常用方法

字符串不可变，方法都是**返回新字符串**。

```python
s = "  Hello, World  "
s.strip()               # → 'Hello, World' 去两端空白
s.lower()               # 全小写
s.upper()               # 全大写
s.replace("l", "L")     # 替换
"a,b,c".split(",")      # → ['a','b','c'] 切成列表
"-".join(["a", "b"])    # → 'a-b' 合成字符串
"hello".startswith("he")    # → True
"hello".find("l")       # → 2  找不到返回 -1
"hello".count("l")      # → 2
"abc".isalpha()         # → True 全是字母
"123".isdigit()         # → True 全是数字
```

### 常见坑

循环里用 `+=` 拼大量字符串很慢，
先放进列表，最后 `join`：

```python
parts = []
for i in range(3):
    parts.append(str(i))
"".join(parts)          # → '012'
```

## 6. 流程控制

### if

```python
score = 85
if score >= 90:
    print("优")
elif score >= 60:
    print("及格")      # 命中这里就不再往下判断
else:
    print("不及格")
```

一行写法（三元表达式）：

```python
r = "成年" if age >= 18 else "未成年"
# 读法：条件成立取前面，否则取后面
```

### for：遍历

`for 变量 in 可迭代对象:` 逐个取出。

```python
for ch in "abc":
    print(ch)           # a b c 各一行

for n in [10, 20]:
    print(n)
```

`range(n)` 生成 `0 ~ n-1`：

```python
list(range(5))          # → [0,1,2,3,4]
list(range(1, 6))       # → [1,2,3,4,5]
list(range(0, 10, 3))   # → [0,3,6,9]  步长3
list(range(5, 0, -1))   # → [5,4,3,2,1]
```

**enumerate**：要下标 + 元素：

```python
for i, v in enumerate(["a", "b"]):
    print(i, v)         # 0 a / 1 b

for i, v in enumerate(["a", "b"], 1):
    print(i, v)         # 从 1 开始：1 a / 2 b
```

**zip**：并排遍历多个序列：

```python
names = ["Tom", "Amy"]
ages = [20, 18]
for n, a in zip(names, ages):
    print(n, a)         # Tom 20 / Amy 18
```

遍历字典：

```python
d = {"a": 1, "b": 2}
for k in d:             # 默认遍历键
    print(k)
for k, v in d.items():  # 同时拿键和值
    print(k, v)
```

### while

条件成立就一直循环。

```python
n = 3
while n > 0:
    print(n)
    n -= 1              # 别忘了改变条件，否则死循环
# → 3 2 1
```

### break / continue / else

```python
for n in range(10):
    if n == 2:
        continue        # 跳过本次，进入下一轮
    if n == 5:
        break           # 彻底结束循环
    print(n)
# → 0 1 3 4
```

循环的 `else`：**没有被 break 打断**才执行。

```python
for n in [1, 3, 5]:
    if n % 2 == 0:
        print("有偶数")
        break
else:
    print("全是奇数")
# → 全是奇数
```

### match（3.10+）

类似 switch，但更强：

```python
def show(x):
    match x:
        case 200:
            return "OK"
        case 404 | 410:     # 多个值用 |
            return "没有"
        case [a, b]:        # 匹配长度为2的列表
            return f"两项 {a},{b}"
        case {"name": n}:   # 匹配字典
            return f"名字 {n}"
        case _:             # 其他（默认）
            return "未知"

show([1, 2])    # → '两项 1,2'
```

### pass

空占位，让语法合法：

```python
def todo():
    pass                # 以后再写
```

## 7. 列表、元组、字典、集合

选择指南：

| 要做什么 | 用 |
|---|---|
| 有序、可改的一组数据 | list |
| 有序、不让改的一组数据 | tuple |
| 通过"名字"找值 | dict |
| 去重、判断是否存在 | set |

### 列表 list

```python
a = [3, 1, 2]
a.append(4)         # 末尾加 → [3,1,2,4]
a.insert(0, 9)      # 指定位置插入
a.extend([5, 6])    # 追加多个
a.remove(9)         # 删第一个等于9的
a.pop()             # 弹出并返回末尾
a.pop(0)            # 弹出下标0
len(a)              # 个数
a[0]                # 取值
a[1:3]              # 切片（同字符串）
2 in a              # 是否存在
a.index(1)          # 值的下标
```

排序：

```python
a = [3, 1, 2]
a.sort()                # 原地排序，a 变了
b = sorted(a)           # 返回新列表，a 不变
sorted(a, reverse=True) # 降序
sorted(["bb", "a"], key=len)
# key 指定"按什么排" → ['a', 'bb']
```

二维列表：

```python
grid = [[1, 2], [3, 4]]
grid[1][0]          # → 3  第2行第1列
```

> 坑：`[[0] * 3] * 3` 三行指向同一个列表。
> 正确：`[[0] * 3 for _ in range(3)]`

### 元组 tuple

和列表一样，但**不能修改**。

```python
t = (1, 2, 3)
t2 = (1,)           # 单元素必须加逗号
x, y, z = t         # 解包：拆开赋值
first, *rest = t    # first=1, rest=[2,3]
```

函数"返回多个值"其实就是返回元组。

### 字典 dict

键值对：用**键**快速找到**值**。

```python
d = {"name": "Tom", "age": 20}
d["name"]           # → 'Tom'
d["city"] = "北京"   # 新增或修改
d["x"]              # 键不存在 → KeyError
d.get("x")          # 不存在返回 None
d.get("x", 0)       # 不存在返回默认值 0
"name" in d         # → True  判断键
del d["age"]        # 删除
d.pop("city")       # 删除并返回值

list(d.keys())      # 所有键
list(d.values())    # 所有值
list(d.items())     # 所有 (键, 值)
```

合并：

```python
{"a": 1} | {"b": 2}         # → {'a':1,'b':2} (3.9+)
{**{"a": 1}, **{"b": 2}}    # 老写法，同样效果
```

### 集合 set

**不重复**且无序。

```python
s = {1, 2, 2, 3}    # → {1, 2, 3}
s.add(4)
s.discard(9)        # 不存在也不报错
a, b = {1, 2, 3}, {2, 3, 4}
a | b               # 并集 {1,2,3,4}
a & b               # 交集 {2,3}
a - b               # 差集 {1}
a ^ b               # 只在一边的 {1,4}
```

空集合必须写 `set()`，
因为 `{}` 是空字典。

## 8. 推导式

**一句话生成新容器**，是 Python 的招牌。

### 先看普通写法

```python
res = []
for x in range(5):
    res.append(x * x)
# res → [0, 1, 4, 9, 16]
```

### 推导式写法

读法：`[结果 for 变量 in 序列 if 条件]`

```python
[x * x for x in range(5)]
# → [0, 1, 4, 9, 16]

[x for x in range(10) if x % 2 == 0]
# → [0, 2, 4, 6, 8]  只留偶数

["偶" if x % 2 == 0 else "奇" for x in range(3)]
# → ['偶', '奇', '偶']  条件表达式在前面
```

嵌套（拍平二维列表）：

```python
grid = [[1, 2], [3, 4]]
[n for row in grid for n in row]
# → [1, 2, 3, 4]
# 读法：先外层 row，再内层 n，顺序同普通循环
```

字典、集合推导式：

```python
{x: x * x for x in range(3)}
# → {0: 0, 1: 1, 2: 4}
{c for c in "hello"}
# → {'h','e','l','o'}  去重
```

生成器表达式（用圆括号，不立即算，省内存）：

```python
sum(x * x for x in range(1000000))
```

> 推导式太长就拆成 for 循环，可读性第一。

## 9. 函数

### 定义和调用

```python
def add(a, b):          # def 名字(参数):
    return a + b        # return 返回结果

add(1, 2)               # → 3
```

没写 `return`，返回 `None`。
遇到 `return` 函数立刻结束。

### 默认参数、关键字参数

```python
def hi(name="世界", mark="!"):
    return f"你好, {name}{mark}"

hi()                    # → '你好, 世界!'
hi("Tom")               # → '你好, Tom!'
hi(mark="?")            # → '你好, 世界?' 指定名字
```

### 默认参数的大坑

```python
def bad(x, lst=[]):     # 默认值只创建一次！
    lst.append(x)
    return lst

bad(1)                  # → [1]
bad(2)                  # → [1, 2]  串了！

def good(x, lst=None):
    if lst is None:
        lst = []        # 每次新建
    lst.append(x)
    return lst
```

### 可变参数 *args / **kwargs

```python
def total(*args):       # 多余的位置参数 → 元组
    return sum(args)

total(1, 2, 3)          # → 6

def info(**kwargs):     # 多余的关键字参数 → 字典
    return kwargs

info(a=1, b=2)          # → {'a': 1, 'b': 2}
```

调用时 `*` 和 `**` 是"拆开"：

```python
nums = [1, 2, 3]
total(*nums)            # 等于 total(1, 2, 3)
info(**{"a": 1})        # 等于 info(a=1)
```

### 多个返回值

```python
def minmax(xs):
    return min(xs), max(xs)     # 返回元组

lo, hi = minmax([3, 1, 2])      # 解包
# → lo=1, hi=3
```

### 函数是"一等公民"

函数可以像数据一样传来传去：

```python
def apply(f, x):
    return f(x)

apply(abs, -5)          # → 5
apply(str.upper, "a")   # → 'A'
```

### lambda：一行匿名函数

```python
sq = lambda x: x * x    # 参数: 返回值
sq(4)                   # → 16

sorted(["bb", "a", "ccc"], key=lambda s: -len(s))
# → ['ccc', 'bb', 'a']  按长度从长到短
```

### 作用域

函数内的变量默认是**局部**的。

```python
count = 0
def inc():
    global count        # 声明要改全局变量
    count += 1
```

嵌套函数改外层变量用 `nonlocal`：

```python
def outer():
    n = 0
    def inner():
        nonlocal n
        n += 1
        return n
    return inner

f = outer()
f()    # → 1
f()    # → 2   n 被记住了（这叫闭包）
```

### 常用内置函数

```python
len([1, 2])         # → 2
sum([1, 2, 3])      # → 6
min(3, 1, 2)        # → 1
max([3, 1, 2])      # → 3
abs(-3)             # → 3
round(3.14159, 2)   # → 3.14
any([0, 1])         # → True  有一个真
all([1, 0])         # → False 全部真才为真
list(map(str, [1, 2]))      # → ['1','2']
list(filter(None, [0, 1]))  # → [1]
list(reversed([1, 2]))      # → [2, 1]
```

## 10. 类与对象

### 怎么理解

- **类**：图纸（描述有什么属性、能做什么）
- **对象**：按图纸造出来的具体东西

```python
class Person:
    species = "人"          # 类属性：所有人共有

    def __init__(self, name, age):
        # 创建对象时自动调用，用来设置初始值
        self.name = name    # 实例属性：每个人自己的
        self.age = age

    def hello(self):        # 方法：第一个参数是 self
        return f"我是{self.name}"

p = Person("Tom", 20)       # 创建对象
p.name                      # → 'Tom'
p.hello()                   # → '我是Tom'
```

`self` 就是"这个对象自己"，
调用 `p.hello()` 时 Python 自动把 `p` 传给 `self`。

### 继承

子类自动拥有父类的一切，还能添加或重写。

```python
class Student(Person):
    def __init__(self, name, age, grade):
        super().__init__(name, age)  # 先让父类初始化
        self.grade = grade

    def hello(self):                 # 重写父类方法
        return super().hello() + "，学生"

Student("Amy", 18, 3).hello()
# → '我是Amy，学生'
```

### 让对象会 print

```python
class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __str__(self):
        return f"({self.x}, {self.y})"

print(Point(1, 2))      # → (1, 2)
```

### 属性、类方法、静态方法

```python
class Circle:
    def __init__(self, r):
        self.r = r

    @property               # 像属性一样用，不用加括号
    def area(self):
        return 3.14 * self.r ** 2

    @classmethod            # 第一个参数是类 cls
    def unit(cls):
        return cls(1)       # 造一个半径1的圆

    @staticmethod           # 和类无关的工具函数
    def pi():
        return 3.14

Circle(2).area              # → 12.56
Circle.unit().r             # → 1
```

### 常见魔术方法

双下划线方法让对象支持内置语法：

```python
__init__    # 创建对象
__str__     # print(x)
__len__     # len(x)
__eq__      # x == y
__lt__      # x < y（可用于排序）
__getitem__ # x[i]
__iter__    # for a in x
__call__    # x()
```

## 11. 异常处理

出错时程序会"抛出异常"并中止；
`try` 可以接住它，让程序继续。

```python
try:
    n = int(input("数字: "))
    print(10 / n)
except ValueError:              # 输入不是数字
    print("请输入数字")
except ZeroDivisionError:       # 除以 0
    print("不能为 0")
except Exception as e:          # 兜底，e 是错误信息
    print("其他错误:", e)
else:
    print("没出错才执行")
finally:
    print("无论如何都执行")
```

执行顺序：
`try` 出错 → 找匹配的 `except` →
`finally` 一定执行。

主动抛出异常：

```python
def age_check(n):
    if n < 0:
        raise ValueError("年龄不能为负")
    return n
```

自定义异常：

```python
class MyError(Exception):
    pass

raise MyError("出事了")
```

> 不要写空的 `except:` 吞掉所有错误，
> 至少要打印出来，不然排查会很痛苦。

## 12. 文件操作

**永远用 `with`**：离开代码块时文件自动关闭。

```python
# 读
with open("a.txt", encoding="utf-8") as f:
    text = f.read()         # 整个文件 → 字符串

with open("a.txt", encoding="utf-8") as f:
    for line in f:          # 一行一行读（省内存）
        print(line.strip()) # strip 去掉末尾换行
```

```python
# 写（覆盖）
with open("b.txt", "w", encoding="utf-8") as f:
    f.write("你好\n")       # 换行要自己写

# 追加
with open("b.txt", "a", encoding="utf-8") as f:
    f.write("再来一行\n")
```

| 模式 | 含义 |
|---|---|
| r | 读（默认） |
| w | 写，**会清空原内容** |
| a | 追加 |
| b | 二进制，如 `rb` |

路径用 pathlib，更省事：

```python
from pathlib import Path

p = Path("data") / "a.txt"      # 用 / 拼路径
p.exists()                      # 是否存在
p.read_text(encoding="utf-8")   # 一次读完
p.write_text("hi", encoding="utf-8")
```

JSON（字典和文本互转）：

```python
import json

s = json.dumps({"名": 1}, ensure_ascii=False)
# → '{"名": 1}'
json.loads('{"a": 1}')
# → {'a': 1}
```

## 13. 模块与包

**模块** = 一个 `.py` 文件，
**import** 就是把别人写好的功能拿来用。

```python
import math
math.sqrt(16)               # → 4.0

from math import pi, sqrt   # 只拿需要的
sqrt(9)                     # → 3.0

import numpy as np          # 起别名，少打字
```

常用标准库：

```python
import os               # 操作系统
import sys              # 命令行参数 sys.argv
import random           # random.randint(1, 6)
from datetime import datetime
datetime.now()
from collections import Counter, defaultdict
```

自己写模块：

```python
# utils.py
def hi():
    print("hi")

# main.py（同一文件夹）
from utils import hi
hi()
```

入口判断：

```python
if __name__ == "__main__":
    main()
# 直接运行本文件才执行；
# 被别人 import 时不会执行。
```

## 14. 生成器与装饰器

### 生成器：用到才算

`yield` 让函数变成"可暂停的函数"，
每次取值才执行到下一个 `yield`。

```python
def count(n):
    i = 0
    while i < n:
        yield i         # 交出一个值，然后暂停
        i += 1

for x in count(3):
    print(x)            # 0 1 2
```

好处：**可以表示无限序列**，又不占内存。

```python
def naturals():
    n = 0
    while True:         # 死循环也没事，用多少算多少
        yield n
        n += 1
```

### 装饰器：给函数"加外衣"

不改原函数，给它加额外功能（计时、日志等）。

```python
import time
from functools import wraps

def timer(fn):
    @wraps(fn)                  # 保留原函数的名字
    def wrapper(*args, **kwargs):
        t = time.time()
        r = fn(*args, **kwargs) # 调用原函数
        print(f"耗时 {time.time() - t:.2f}s")
        return r
    return wrapper

@timer                          # 等于 work = timer(work)
def work():
    time.sleep(0.1)

work()
# → 耗时 0.10s
```

### 迭代器

```python
it = iter([1, 2])
next(it)        # → 1
next(it)        # → 2
next(it)        # 没有了 → StopIteration
```

`for` 循环底层就是不停调用 `next`。

## 15. 上下文管理器

`with` 保证"进来时准备、出去时清理"，
即使中间出错也会清理。

```python
class Timer:
    def __enter__(self):        # 进入 with 时
        self.t = time.time()
        return self

    def __exit__(self, *args):  # 离开 with 时
        print(f"{time.time() - self.t:.2f}s")

with Timer():
    time.sleep(0.1)
```

更简单的写法：

```python
from contextlib import contextmanager

@contextmanager
def tag(name):
    print(f"<{name}>")     # 进入前
    yield                  # with 块在这里执行
    print(f"</{name}>")    # 离开后

with tag("p"):
    print("内容")
# → <p> / 内容 / </p>
```

## 16. 类型注解与 dataclass

### 类型注解

给人看的"提示"，**运行时不强制**，
但编辑器和检查工具会据此帮你找错。

```python
def add(a: int, b: int) -> int:
    return a + b

names: list[str] = ["a", "b"]
ages: dict[str, int] = {"a": 1}
maybe: int | None = None    # 3.10+：可能是 int 或 None
```

### dataclass：省掉样板代码

只写字段，自动生成 `__init__`、`__repr__`、`__eq__`。

```python
from dataclasses import dataclass, field

@dataclass
class Point:
    x: int
    y: int = 0                          # 默认值
    tags: list[str] = field(default_factory=list)
    # 列表默认值要用 field，原因同"默认参数坑"

p = Point(1, 2)
print(p)        # → Point(x=1, y=2, tags=[])
p == Point(1, 2)    # → True
```

## 17. 常用命令

```bash
python --version
python main.py
python -m venv .venv         # 创建虚拟环境
.venv\Scripts\activate       # Windows 激活
source .venv/bin/activate    # Mac/Linux 激活
pip install requests         # 安装库
pip install -r requirements.txt
pip freeze > requirements.txt
pip list
python -m pytest             # 跑测试
```

虚拟环境：每个项目一套独立的库，
互不干扰。**建议每个项目都建一个。**

---

## 18. 巧妙组合（重点）

下面每个例子都只用前面学过的语法，
但组合起来会有"原来还能这样"的感觉。
先自己猜结果，再看 `# →`。

### 1）斐波那契：一行搞定迭代

```python
a, b = 0, 1
for _ in range(10):
    print(a, end=" ")
    a, b = b, a + b
# → 0 1 1 2 3 5 8 13 21 34
```

启发：`a, b = b, a + b` 右边先全部算好，
再同时赋值，所以不需要临时变量。
`_` 表示"这个变量我不用"。

### 2）布尔值也是数字：FizzBuzz

```python
for i in range(1, 16):
    print("Fizz" * (i % 3 == 0)
          + "Buzz" * (i % 5 == 0) or i)
```

启发：`True` 是 1、`False` 是 0，
所以 `"Fizz" * True` 是 `"Fizz"`，
`"Fizz" * False` 是 `""`（空串 = 假）。
两段都空，`or` 就取后面的 `i`。

### 3）字典当 switch：用数据代替 if

```python
ops = {
    "+": lambda a, b: a + b,
    "-": lambda a, b: a - b,
    "*": lambda a, b: a * b,
}

def calc(a, op, b):
    return ops[op](a, b)

calc(3, "+", 4)     # → 7
calc(3, "*", 4)     # → 12
```

启发：函数也是值，能放进字典。
新增运算只需加一行，不用改逻辑。

### 4）用 zip 转置矩阵

```python
m = [[1, 2, 3],
     [4, 5, 6]]

list(zip(*m))
# → [(1, 4), (2, 5), (3, 6)]  行变列

[sum(col) for col in zip(*m)]
# → [5, 7, 9]  每列求和
```

启发：`*m` 把每一行拆成独立参数，
`zip` 再把它们"竖着"拼起来。

### 5）顺时针旋转矩阵

```python
m = [[1, 2], [3, 4]]
[list(r) for r in zip(*m[::-1])]
# → [[3, 1], [4, 2]]
```

启发：先反转行（`[::-1]`），再转置（`zip(*)`），
两个小技巧叠加就是旋转 90°。

### 6）相邻元素之差

```python
nums = [1, 4, 9, 16]
[b - a for a, b in zip(nums, nums[1:])]
# → [3, 5, 7]
```

启发：`nums` 和"去掉第一个的 nums"错位对齐，
`zip` 就自动配成相邻的一对。

### 7）去重并保持顺序

```python
a = [3, 1, 3, 2, 1]
list(dict.fromkeys(a))
# → [3, 1, 2]
```

启发：字典的键不能重复，
而且 3.7 起保持插入顺序。
（`set(a)` 也能去重，但会丢顺序。）

### 8）两个列表变字典

```python
keys = ["name", "age"]
vals = ["Tom", 20]
dict(zip(keys, vals))
# → {'name': 'Tom', 'age': 20}

d = {"a": 1, "b": 2}
{v: k for k, v in d.items()}
# → {1: 'a', 2: 'b'}  键值互换
```

### 9）一行统计词频

```python
from collections import Counter

text = "to be or not to be"
Counter(text.split()).most_common(2)
# → [('to', 2), ('be', 2)]
```

自己实现的版本，体会 `get` 的默认值：

```python
cnt = {}
for w in text.split():
    cnt[w] = cnt.get(w, 0) + 1
# → {'to': 2, 'be': 2, 'or': 1, 'not': 1}
```

### 10）分组：defaultdict

```python
from collections import defaultdict

words = ["apple", "bob", "cat", "dog", "egg"]
g = defaultdict(list)       # 缺失的键自动给 []
for w in words:
    g[len(w)].append(w)
dict(g)
# → {5: ['apple'], 3: ['bob','cat','dog','egg']}
```

启发："先判断键在不在"这类代码全省了。

### 11）多级排序：元组比较

```python
stu = [("Tom", 90), ("Amy", 95), ("Bob", 90)]
sorted(stu, key=lambda s: (-s[1], s[0]))
# → [('Amy', 95), ('Bob', 90), ('Tom', 90)]
```

启发：`key` 返回元组，先比第一项，
相同再比第二项。分数取负 = 从高到低，
名字不取负 = 从 A 到 Z。

### 12）布尔求和：数有几个满足条件

```python
nums = [1, 5, 8, 3, 9]
sum(n > 4 for n in nums)
# → 3
```

启发：每个 `True` 当 1，求和就是计数。

### 13）any / all + 生成器

```python
any(c.isdigit() for c in "abc1")    # → True
all(c.isalpha() for c in "abc1")    # → False

# 判断素数：n 不能被 2~√n 整除
def is_prime(n):
    return n > 1 and all(
        n % d for d in range(2, int(n ** .5) + 1)
    )

[n for n in range(20) if is_prime(n)]
# → [2, 3, 5, 7, 11, 13, 17, 19]
```

启发：`n % d` 为 0 就是假，
`all` 要求每个都"非 0"，也就是都除不尽。

### 14）for-else：找不到才执行

```python
for n in range(2, 12):
    for d in range(2, n):
        if n % d == 0:
            break               # 找到因数，不是素数
    else:
        print(n, end=" ")       # 没 break 才是素数
# → 2 3 5 7 11
```

### 15）切片的花样

```python
s = "上海自来水来自海上"
s == s[::-1]                # → True  回文

a = list(range(1, 8))
[a[i:i + 3] for i in range(0, len(a), 3)]
# → [[1,2,3], [4,5,6], [7]]  每3个一组

a[::2]      # → [1, 3, 5, 7]  奇数位
a[1::2]     # → [2, 4, 6]     偶数位
```

### 16）用 or 设置默认值

```python
def greet(name=None):
    name = name or "游客"
    return f"你好, {name}"

greet()         # → '你好, 游客'
greet("Tom")    # → '你好, Tom'
```

> 注意：`0`、`""` 也会被当成"空"，
> 需要区分时用 `if name is None`。

### 17）用 * 合并与拆分

```python
a, b = [1, 2], [3, 4]
[*a, *b]            # → [1, 2, 3, 4]
[0, *a, 9]          # → [0, 1, 2, 9]

first, *mid, last = [1, 2, 3, 4, 5]
# first=1, mid=[2,3,4], last=5

print(*a, sep=" | ")
# → 1 | 2
```

### 18）无限序列 + 切一段

```python
from itertools import islice

def fib():
    a, b = 0, 1
    while True:             # 无限！
        yield a
        a, b = b, a + b

list(islice(fib(), 8))
# → [0, 1, 1, 2, 3, 5, 8, 13]
```

启发：生成器 + `islice` = 只算需要的那一段。

### 19）装饰器：一行加缓存

```python
from functools import cache

@cache                      # 记住算过的结果
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

fib(80)
# → 23416728348467685  瞬间出结果
```

启发：没有 `@cache` 这个递归会慢到算不完，
加一行就变成线性。

### 20）布尔当下标

```python
age = 20
["未成年", "成年"][age >= 18]
# → '成年'
```

启发：`False` 是 0，`True` 是 1，
可以直接当列表下标。（读不懂时用三元表达式更清楚。）

### 21）enumerate + 字典：下标映射

```python
dict(enumerate("abc"))
# → {0: 'a', 1: 'b', 2: 'c'}

pos = {c: i for i, c in enumerate("abc")}
pos["c"]
# → 2  反查：字符在哪个位置
```

### 22）一行读完统计：文件 + 生成器

```python
with open("a.txt", encoding="utf-8") as f:
    n = sum(1 for line in f if line.strip())
# n = 非空行数，且不会一次把文件读进内存
```

### 23）九九乘法表

```python
for i in range(1, 4):
    print(" ".join(
        f"{j}x{i}={i * j}" for j in range(1, i + 1)
    ))
# → 1x1=1
# → 1x2=2 2x2=4
# → 1x3=3 2x3=6 3x3=9
```

### 小结：这些技巧背后的几个"套路"

1. **数据驱动**：用字典/列表表示规则，代替一长串 `if`
2. **错位 + zip**：处理"相邻""配对"问题
3. **布尔是数字**：计数、选择、重复都能用
4. **生成器 + 惰性**：只算需要的，才能处理"无限"
5. **解包 `*`**：合并、拆分、转置的万能工具
6. **一句话写不清楚，就拆开写**
