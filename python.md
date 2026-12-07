# Python 语法笔记

基础语法 + 简单复合语法。代码行已尽量缩短，方便手机查看。

## 目录

1. 基础
2. 数据类型
3. 运算符
4. 字符串
5. 流程控制
6. 列表、元组、字典、集合
7. 推导式
8. 函数
9. 类与对象
10. 异常处理
11. 文件操作
12. 模块与包
13. 生成器与装饰器
14. 上下文管理器
15. 类型注解与 dataclass
16. 常用命令

---

## 1. 基础

```python
# 单行注释
"""
多行字符串，
常用作文档注释
"""

print("Hello, Python")

name = "Tom"
age = 20
a, b = 1, 2
a, b = b, a        # 交换
x = y = 0
```

- 用缩进（4 个空格）表示代码块
- 没有分号，没有花括号
- 变量不需要声明类型

```python
input("请输入: ")      # 读取输入，返回 str
type(age)             # <class 'int'>
isinstance(age, int)  # True
```

## 2. 数据类型

```python
n = 10            # int
f = 3.14          # float
c = 1 + 2j        # complex
s = "text"        # str
b = True          # bool
z = None          # 空值
```

类型转换：

```python
int("42")
float("3.5")
str(100)
bool(0)        # False
bool("")       # False
bool([])       # False
list("abc")    # ['a','b','c']
```

假值：`0`、`0.0`、`""`、`[]`、`{}`、`()`、`set()`、`None`、`False`。

## 3. 运算符

```python
+  -  *  /  //  %  **
7 / 2     # 3.5
7 // 2    # 3 整除
7 % 2     # 1
2 ** 10   # 1024

== != < > <= >=
1 < x < 10          # 链式比较

and  or  not
in   not in
is   is not

+= -= *= /= //= %= **=
& | ^ ~ << >>
```

海象运算符（3.8+）：

```python
if (n := len(items)) > 3:
    print(n)
```

## 4. 字符串

```python
s = "Hello"
s2 = 'World'
s3 = """多行
字符串"""

s[0]        # 'H'
s[-1]       # 'o'
s[1:3]      # 'el'
s[::-1]     # 反转
len(s)
s + s2
s * 3
```

f-string：

```python
name, n = "Tom", 3.14159
f"你好, {name}"
f"{n:.2f}"        # 3.14
f"{42:05d}"       # 00042
f"{1000000:,}"    # 1,000,000
f"{name!r}"
```

常用方法：

```python
s.upper()
s.lower()
s.strip()
s.split(",")
",".join(["a", "b"])
s.replace("a", "b")
s.startswith("He")
s.endswith("lo")
s.find("l")
s.count("l")
"abc".isalpha()
"123".isdigit()
```

## 5. 流程控制

### if

```python
if x > 0:
    print("正")
elif x == 0:
    print("零")
else:
    print("负")

# 三元表达式
r = "成年" if age >= 18 else "未成年"
```

### for

```python
for i in range(5):        # 0..4
    print(i)

for i in range(1, 10, 2): # 1,3,5,7,9
    pass

for i, v in enumerate(["a", "b"]):
    print(i, v)

for a, b in zip([1, 2], ["x", "y"]):
    print(a, b)

for k, v in {"a": 1}.items():
    print(k, v)
```

### while

```python
while n > 0:
    n -= 1
    if n == 3:
        continue
    if n == 1:
        break
else:
    print("没有被 break 才执行")
```

### match（3.10+）

```python
match code:
    case 200:
        print("OK")
    case 404 | 410:
        print("没有")
    case [x, y]:
        print(x, y)
    case _:
        print("其他")
```

### pass

```python
if x:
    pass   # 占位
```

## 6. 列表、元组、字典、集合

### 列表 list（可变）

```python
a = [1, 2, 3]
a.append(4)
a.insert(0, 9)
a.extend([5, 6])
a.remove(9)
a.pop()        # 弹出末尾
a.pop(0)
a.sort()
a.sort(reverse=True)
a.reverse()
len(a)
a[1:3]
a[::-1]
sorted(a)      # 返回新列表
2 in a
a.index(3)
a.count(3)
```

二维列表：

```python
grid = [[1, 2], [3, 4]]
grid[1][0]   # 3
```

### 元组 tuple（不可变）

```python
t = (1, 2, 3)
t2 = (1,)       # 单元素要加逗号
x, y, z = t     # 解包
first, *rest = t
```

### 字典 dict

```python
d = {"a": 1, "b": 2}
d["c"] = 3
d["a"]
d.get("x")          # None
d.get("x", 0)       # 默认值
"a" in d
del d["a"]
d.pop("b")
d.keys()
d.values()
d.items()
d.update({"z": 9})
d.setdefault("k", [])

for k, v in d.items():
    print(k, v)

d1 | d2             # 合并（3.9+）
```

### 集合 set

```python
s = {1, 2, 3}
s.add(4)
s.remove(1)
s.discard(100)       # 不存在不报错
a | b                # 并集
a & b                # 交集
a - b                # 差集
a ^ b                # 对称差
```

- 集合元素唯一且无序
- 列表去重：`list(set(a))`

## 7. 推导式

```python
# 列表推导式
sq = [x * x for x in range(5)]
ev = [x for x in range(10) if x % 2 == 0]
fl = [n for row in grid for n in row]

# 字典推导式
d = {k: v for k, v in zip("abc", [1, 2, 3])}
inv = {v: k for k, v in d.items()}

# 集合推导式
s = {x % 3 for x in range(10)}

# 生成器表达式（惰性）
g = (x * x for x in range(10))
sum(x * x for x in range(10))
```

## 8. 函数

```python
def add(a, b):
    return a + b

# 默认参数
def hi(name="世界"):
    print(f"你好, {name}")

# 关键字参数
hi(name="Tom")

# 可变参数
def total(*args):
    return sum(args)

def info(**kwargs):
    for k, v in kwargs.items():
        print(k, v)

total(1, 2, 3)
info(a=1, b=2)

# 解包传参
total(*[1, 2, 3])
info(**{"a": 1})

# 多返回值（其实是元组）
def minmax(xs):
    return min(xs), max(xs)

lo, hi_ = minmax([3, 1, 2])
```

默认参数陷阱：

```python
def bad(x, lst=[]):      # 错误：共享同一个列表
    lst.append(x)
    return lst

def good(x, lst=None):
    if lst is None:
        lst = []
    lst.append(x)
    return lst
```

### lambda

```python
sq = lambda x: x * x
sorted(words, key=lambda w: len(w))
list(map(lambda x: x + 1, [1, 2]))
list(filter(lambda x: x > 1, [1, 2, 3]))
```

### 作用域

```python
count = 0
def inc():
    global count
    count += 1

def outer():
    n = 0
    def inner():
        nonlocal n
        n += 1
    inner()
```

### 内置函数

```python
len  sum  min  max  abs  round
sorted  reversed  enumerate  zip
map  filter  any  all  range
```

## 9. 类与对象

```python
class Person:
    species = "人"          # 类属性

    def __init__(self, name, age):
        self.name = name    # 实例属性
        self.age = age

    def hello(self):
        return f"我是{self.name}"

    def __str__(self):
        return f"Person({self.name})"

p = Person("Tom", 20)
p.hello()
print(p)
```

### 继承

```python
class Student(Person):
    def __init__(self, name, age, grade):
        super().__init__(name, age)
        self.grade = grade

    def hello(self):         # 重写
        return super().hello() + "，学生"
```

### 类方法、静态方法、属性

```python
class Circle:
    def __init__(self, r):
        self._r = r

    @property
    def area(self):
        return 3.14 * self._r ** 2

    @classmethod
    def unit(cls):
        return cls(1)

    @staticmethod
    def pi():
        return 3.14
```

### 常见魔术方法

```python
__init__    # 构造
__str__     # print 显示
__repr__    # 调试显示
__len__     # len(x)
__eq__      # ==
__lt__      # <
__getitem__ # x[i]
__iter__    # 迭代
__call__    # x()
```

## 10. 异常处理

```python
try:
    n = int(input())
    r = 10 / n
except ValueError:
    print("不是数字")
except ZeroDivisionError as e:
    print("除零", e)
except (TypeError, KeyError):
    pass
except Exception as e:
    print("其他错误", e)
else:
    print("没出错才执行")
finally:
    print("总会执行")
```

主动抛出与自定义：

```python
raise ValueError("参数错误")

class MyError(Exception):
    pass

raise MyError("自定义")
```

## 11. 文件操作

```python
# 读取
with open("a.txt", "r", encoding="utf-8") as f:
    text = f.read()          # 全部
    # f.readline()           # 一行
    # f.readlines()          # 列表

for line in open("a.txt", encoding="utf-8"):
    print(line.strip())

# 写入
with open("b.txt", "w", encoding="utf-8") as f:
    f.write("你好\n")

# 追加
with open("b.txt", "a", encoding="utf-8") as f:
    f.write("追加\n")
```

模式：`r` 读，`w` 覆盖写，`a` 追加，`b` 二进制。

路径与 JSON：

```python
from pathlib import Path
p = Path("data") / "a.txt"
p.exists()
p.read_text(encoding="utf-8")

import json
json.dumps({"a": 1}, ensure_ascii=False)
json.loads('{"a": 1}')
```

## 12. 模块与包

```python
import math
import os, sys
from datetime import datetime
from collections import Counter, defaultdict
import numpy as np

math.sqrt(16)
datetime.now()
Counter("hello")       # 计数
```

自己的模块：

```python
# utils.py
def hi():
    print("hi")

# main.py
from utils import hi
hi()
```

入口判断：

```python
if __name__ == "__main__":
    main()
```

## 13. 生成器与装饰器

### 生成器

```python
def count(n):
    i = 0
    while i < n:
        yield i
        i += 1

for x in count(3):
    print(x)
```

### 装饰器

```python
import time
from functools import wraps

def timer(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        t = time.time()
        r = fn(*args, **kwargs)
        print(f"耗时 {time.time() - t:.3f}s")
        return r
    return wrapper

@timer
def work():
    time.sleep(0.1)
```

### 迭代器

```python
it = iter([1, 2, 3])
next(it)   # 1
next(it)   # 2
```

## 14. 上下文管理器

```python
class Timer:
    def __enter__(self):
        self.t = time.time()
        return self

    def __exit__(self, *exc):
        print(time.time() - self.t)

with Timer():
    time.sleep(0.1)
```

用 contextlib 更简单：

```python
from contextlib import contextmanager

@contextmanager
def tag(name):
    print(f"<{name}>")
    yield
    print(f"</{name}>")

with tag("p"):
    print("内容")
```

## 15. 类型注解与 dataclass

```python
def add(a: int, b: int) -> int:
    return a + b

names: list[str] = ["a", "b"]
ages: dict[str, int] = {"a": 1}
maybe: int | None = None      # 3.10+
```

dataclass：

```python
from dataclasses import dataclass, field

@dataclass
class Point:
    x: int
    y: int = 0
    tags: list[str] = field(default_factory=list)

p = Point(1, 2)
print(p)           # Point(x=1, y=2, tags=[])
```

## 16. 常用命令

```bash
python --version
python main.py
python -m venv .venv
.venv\Scripts\activate      # Windows
source .venv/bin/activate   # Mac/Linux
pip install requests
pip install -r requirements.txt
pip freeze > requirements.txt
pip list
python -m pytest
```

## 综合示例

统计单词出现次数：

```python
from collections import Counter

text = "python is fun python is easy"
count = Counter(text.split())

for word, n in sorted(count.items()):
    print(f"{word}: {n}")

top = count.most_common(1)[0]
print("最多:", top)
```
