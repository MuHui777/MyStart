# JavaScript & TypeScript 语法笔记（初学者版）

两者合并：**TypeScript = JavaScript + 类型**。
所以先学 JS（第一部分），再学 TS 多出来的部分（第二部分）。

每章结构：**怎么理解 → 带注释的代码 → 小技巧 / 常见坑**。

> 手机阅读提示：代码里 `// →` 后面是运行结果。

## 目录

**第一部分：JavaScript**

1. 开始之前
2. 变量
3. 数据类型
4. 运算符
5. 字符串
6. 流程控制
7. 函数
8. 数组
9. 对象
10. Set 与 Map
11. 类
12. 异步（重点）
13. 模块
14. 错误处理
15. JSON 与常用内置

**第二部分：TypeScript**

16. TS 是什么
17. 基础类型注解
18. interface 与 type
19. 联合类型与类型收窄
20. 泛型
21. 函数类型
22. TS 中的类
23. 枚举的替代：as const
24. 工具类型
25. 类型断言与 unknown
26. tsconfig 与命令

**第三部分**

27. 巧妙组合（重点）

---

# 第一部分：JavaScript

## 1. 开始之前

JavaScript（简称 JS）是浏览器唯一原生支持的语言，
也能用 Node.js 在电脑/服务器上运行。

两种运行方式：

```bash
node hello.js        # 用 Node 运行文件
node                 # 进入交互模式，边试边学
```

浏览器里按 `F12` → Console 也能直接敲代码。

最小程序：

```js
console.log("Hello, JS");
// → Hello, JS
```

`console.log` 把内容显示出来，是最常用的调试手段。

JS 的几个"性格"：

- **动态类型**：变量不固定类型，随时可换
- **单线程**：一次只做一件事，靠"异步"处理等待
- **函数是一等公民**：能当参数、当返回值、放进数组
- 语句末尾的分号**可以省略**，但本文都写上，
  避免"自动补分号"带来的坑

> 坑：`return` 后面如果换行再写值，
> JS 会自动在 `return` 后补分号，返回 `undefined`。
> 所以 `return {` 的 `{` 要和 `return` 写在同一行。

## 2. 变量

三个关键字：

```js
let age = 20;         // 可以重新赋值
const name = "Tom";   // 不能重新赋值
var old = 1;          // 老写法，不要用
```

**默认用 `const`**，确实要改再换 `let`。

```js
let n = 1;
n = 2;                // 可以
const m = 1;
// m = 2;             // 报错：不能给常量重新赋值
```

### const 不是"内容不可变"

`const` 锁住的是"标签指向谁"，不是内容：

```js
const arr = [1, 2];
arr.push(3);          // 可以，内容变了
console.log(arr);
// → [ 1, 2, 3 ]
// arr = [];          // 报错：不能换指向
```

### 为什么不用 var

`let/const` 只在所在的 `{ }` 里有效，
`var` 会"泄漏"到整个函数：

```js
if (true) {
  var a = 1;
  let b = 2;
}
console.log(a);
// → 1    var 泄漏出来了
// console.log(b);   // 报错：b 不存在
```

### 经典大坑：循环里的闭包

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
// → 3 3 3     var 只有一个 i

for (let j = 0; j < 3; j++) {
  setTimeout(() => console.log(j), 0);
}
// → 0 1 2     let 每轮都是新的 j
```

### 命名

```js
let userName = 1;     // 变量/函数：小驼峰
const MAX_SIZE = 100; // 常量：全大写（约定）
class UserInfo {}     // 类：大驼峰
```

## 3. 数据类型

JS 有 7 种**原始类型** + 1 种**对象**：

```js
42            // number   整数小数都是它
"hi"          // string
true          // boolean
undefined     // 声明了但没赋值
null          // 明确表示"空"
10n           // bigint   超大整数
Symbol("a")   // symbol   唯一标识（少用）
{ a: 1 }      // object   对象（数组、函数也是）
```

```js
typeof 42          // → 'number'
typeof "hi"        // → 'string'
typeof undefined   // → 'undefined'
typeof [1, 2]      // → 'object'  数组也是对象
typeof null        // → 'object'  历史遗留 bug！
Array.isArray([])  // → true      判断数组用这个
```

### number 的几个特点

```js
0.1 + 0.2          // → 0.30000000000000004 精度误差
5 / 2              // → 2.5   没有整数除法
Math.floor(5 / 2)  // → 2     想要整数就取整
1 / 0              // → Infinity
"abc" * 2          // → NaN   Not a Number
NaN === NaN        // → false！ 判断用 Number.isNaN
```

整数安全范围约 ±9e15，更大用 `bigint`：

```js
2 ** 53 + 1        // → 9007199254740992  不准
2n ** 100n         // → 1267650600228229401496703205376n
```

### undefined 与 null

- `undefined`：**系统**说"还没有值"
  （没赋值的变量、函数没 return、对象没这个属性）
- `null`：**你**说"这里故意是空的"

### 类型转换

```js
Number("42")       // → 42
Number("12px")     // → NaN   严格，整个必须是数字
parseInt("12px")   // → 12    宽松，读到不是数字为止
parseFloat("3.5")  // → 3.5
String(100)        // → '100'
Boolean("")        // → false
```

### 真值与假值

放进 `if` 时，只有这些是"假"：

```js
false  0  -0  0n  ""  null  undefined  NaN
```

其余都是真，**包括空数组 `[]` 和空对象 `{}`**
（这点和 Python 不同！）

```js
if ([]) console.log("空数组是真");
// → 空数组是真
if (!arr.length) console.log("要判断空，看 length");
```

### 值传递与引用传递

- 原始类型：赋值是**复制值**
- 对象/数组：赋值是**复制地址**（两个名字指向同一个）

```js
let a = 1, b = a;
b = 2;
console.log(a);
// → 1   互不影响

const x = [1, 2], y = x;
y.push(3);
console.log(x);
// → [ 1, 2, 3 ]   同一个数组！
```

对象用 `===` 比的是"是不是同一个"：

```js
[1] === [1]        // → false  两个不同的数组
```

## 4. 运算符

```js
7 + 2     // → 9
7 - 2     // → 5
7 * 2     // → 14
7 / 2     // → 3.5
7 % 2     // → 1       取余
2 ** 10   // → 1024    乘方
```

```js
let n = 5;
n += 2;   // n = n + 2 → 7
n++;      // 自增 → 8
n--;      // 自减 → 7
```

### == 与 ===（最重要）

- `==`：会**偷偷转换类型**再比，结果反直觉
- `===`：类型和值都一样才相等

```js
1 == "1"        // → true   怪
0 == ""         // → true   怪
null == undefined   // → true
1 === "1"       // → false  清楚
```

> **永远用 `===` 和 `!==`。**

### 逻辑运算与短路

`&&` `||` 返回的不是 true/false，
而是**决定结果的那个值**：

```js
"" || "默认"        // → '默认'  左边假，取右边
"Tom" || "默认"     // → 'Tom'   左边真，取左边
1 && 2              // → 2       左边真，取右边
0 && 2              // → 0       左边假，直接取左边
!true               // → false
```

### ?? 与 ?.（现代 JS 必学）

`||` 的问题：`0`、`""` 也被当成"没有"：

```js
const count = 0;
count || 10        // → 10   误伤了 0
count ?? 10        // → 0    ?? 只看 null/undefined
```

`?.` 可选链：中间是 null/undefined 就停下，返回 undefined：

```js
const user = { profile: null };
user.profile?.name         // → undefined  不报错
// user.profile.name       // 报错！读 null 的属性
user.getName?.()           // 方法不存在也不报错
arr?.[0]                   // 数组也可以
```

组合：

```js
const city = user.address?.city ?? "未知";
// → '未知'
```

赋值版：

```js
let a = null;
a ??= 5;     // a 是 null/undefined 才赋值 → 5
let b = 0;
b ||= 7;     // b 为假才赋值 → 7
```

### 三元运算符

```js
const r = age >= 18 ? "成年" : "未成年";
```

### 展开运算符 ...

```js
const a = [1, 2], b = [3, 4];
[...a, ...b]         // → [ 1, 2, 3, 4 ]
{ ...{ x: 1 }, y: 2 }  // → { x: 1, y: 2 }
Math.max(...[3, 9, 5])  // → 9
```

## 5. 字符串

单引号、双引号一样，**反引号**功能最强：

```js
const name = "Tom", n = 3;
`你好, ${name}`           // → '你好, Tom'
`${n} + 1 = ${n + 1}`     // → '3 + 1 = 4'
`第一行
第二行`                    // 反引号可以直接换行
```

`${ }` 里能放任何表达式，这叫**模板字符串**。

### 索引与切片

```js
const s = "Hello";
s[0]            // → 'H'
s.at(-1)        // → 'o'    负数从后数
s.slice(1, 3)   // → 'el'   左闭右开
s.slice(-2)     // → 'lo'
s.length        // → 5
```

字符串**不可变**：`s[0] = "x"` 无效。

### 常用方法

方法都**返回新字符串**，原字符串不变。

```js
" hi ".trim()                 // → 'hi'
"Hi".toUpperCase()            // → 'HI'
"Hi".toLowerCase()            // → 'hi'
"a,b,c".split(",")            // → [ 'a', 'b', 'c' ]
["a", "b"].join("-")          // → 'a-b'
"hello".includes("ell")       // → true
"hello".startsWith("he")      // → true
"hello".indexOf("l")          // → 2  没有返回 -1
"a-b-c".replaceAll("-", "+")  // → 'a+b+c'
"ab".repeat(3)                // → 'ababab'
"5".padStart(3, "0")          // → '005'
```

### 坑：length 按 UTF-16 算

```js
"你好".length       // → 2
"😀".length         // → 2   表情占两个单位
[..."😀"].length    // → 1   展开后按字符算
```

## 6. 流程控制

### if

```js
if (score >= 90) {
  console.log("优");
} else if (score >= 60) {
  console.log("及格");
} else {
  console.log("不及格");
}
```

### for 的 5 种写法

```js
// 1) 经典三段式
for (let i = 0; i < 3; i++) {
  console.log(i);              // 0 1 2
}

// 2) for...of：遍历"值"（数组、字符串、Set、Map）
for (const v of ["a", "b"]) {
  console.log(v);              // a b
}

// 3) 要下标：用 entries()
for (const [i, v] of ["a", "b"].entries()) {
  console.log(i, v);           // 0 a / 1 b
}

// 4) for...in：遍历对象的"键"
for (const k in { x: 1, y: 2 }) {
  console.log(k);              // x y
}

// 5) while
let n = 3;
while (n > 0) n--;
```

> 坑：**数组不要用 `for...in`**，
> 它得到的是字符串下标 `"0"`、`"1"`，还可能带出多余的属性。
> 数组用 `for...of`。

`break` 结束整个循环，`continue` 跳过本次。

> `forEach` 里**不能** `break`，
> 需要提前结束就用 `for...of`。

### switch

**每个 case 要写 `break`**，否则会"穿透"继续执行下一个：

```js
switch (day) {
  case 6:
  case 7:                  // 6 和 7 共用
    console.log("周末");
    break;
  case 1:
    console.log("周一");
    break;
  default:
    console.log("工作日");
}
```

很多人更爱用"对象查表"代替 switch（见巧妙组合）。

## 7. 函数

### 三种写法

```js
// 1) 函数声明（会"提升"，可以先用后定义）
function add(a, b) {
  return a + b;
}

// 2) 函数表达式
const add2 = function (a, b) {
  return a + b;
};

// 3) 箭头函数（最常用）
const add3 = (a, b) => a + b;
```

箭头函数的规则：

```js
const sq = x => x * x;         // 一个参数可省括号
const hi = () => "hi";         // 没参数要写 ()
const sum = (a, b) => a + b;   // 单表达式：自动 return
const f = (a, b) => {          // 多语句：要 {} 和 return
  const s = a + b;
  return s * 2;
};
const mk = n => ({ n });       // 返回对象要加圆括号
```

### 默认参数、剩余参数

```js
function hi(name = "世界", mark = "!") {
  return `你好, ${name}${mark}`;
}
hi();             // → '你好, 世界!'
hi("Tom");        // → '你好, Tom!'

function total(...nums) {   // 剩余参数：收成数组
  return nums.reduce((a, b) => a + b, 0);
}
total(1, 2, 3);   // → 6
total(...[4, 5]); // 展开传入 → 9
```

### 只能返回一个值？返回数组或对象再解构

```js
const minmax = xs => [Math.min(...xs), Math.max(...xs)];
const [lo, hi2] = minmax([3, 1, 2]);
// lo = 1, hi2 = 3
```

### 函数是值

```js
const apply = (f, x) => f(x);
apply(Math.abs, -5);           // → 5
apply(s => s + "!", "hi");     // → 'hi!'

const fns = [x => x + 1, x => x * 2];
fns.map(f => f(10));           // → [ 11, 20 ]
```

### 闭包：函数记住外面的变量

```js
function counter() {
  let n = 0;               // 被内部函数"带走"
  return () => ++n;
}
const c = counter();
console.log(c(), c(), c());
// → 1 2 3
```

每次调用 `counter()` 得到**独立**的 `n`。

### 回调：把函数交给别人，等时机到了再调用

```js
[3, 1, 2].forEach(n => console.log(n));
setTimeout(() => console.log("1秒后"), 1000);
```

### this 只需记住一点

对象的方法里用 `this` 指向这个对象。
**对象方法别用箭头函数**（它没有自己的 `this`）：

```js
const p = {
  name: "Tom",
  hi() { return `我是${this.name}`; },   // 推荐
  bad: () => this.name,                  // 不要这样
};
p.hi();    // → '我是Tom'
```

## 8. 数组

```js
const a = [10, 20, 30];
a[0]        // → 10
a.at(-1)    // → 30   最后一个
a.length    // → 3
```

### 增删：会修改原数组

```js
const s = [1, 2, 3];
s.push(4);        // 末尾加 → [1,2,3,4]
s.pop();          // 末尾删并返回 4
s.unshift(0);     // 开头加
s.shift();        // 开头删并返回
s.splice(1, 1);   // 从下标1删1个（还能插入）
```

### 查找

```js
const a = [5, 12, 8];
a.includes(8)               // → true
a.indexOf(12)               // → 1
a.find(x => x > 6)          // → 12   第一个满足的值
a.findIndex(x => x > 6)     // → 1
a.some(x => x > 10)         // → true  有一个满足
a.every(x => x > 1)         // → true  全部满足
```

### 三大函数：map / filter / reduce

它们**不修改原数组**，返回新结果。

```js
const nums = [1, 2, 3, 4];

nums.map(x => x * 2)
// → [ 2, 4, 6, 8 ]      每个元素变换

nums.filter(x => x % 2 === 0)
// → [ 2, 4 ]            留下满足的

nums.reduce((sum, x) => sum + x, 0)
// → 10                  汇总成一个值
```

`reduce(函数(累计值, 当前值), 初始值)`
理解：像滚雪球，每个元素滚进去一次。

```js
// 拆开看 reduce 的过程
// 初始 0
// 0+1=1 → 1+2=3 → 3+3=6 → 6+4=10
```

链式调用：

```js
[1, 2, 3, 4, 5]
  .filter(x => x % 2)      // [1,3,5]
  .map(x => x * x)         // [1,9,25]
  .reduce((a, b) => a + b);// 35
```

### 排序（大坑）

`sort()` 默认**按字符串排序**，而且**修改原数组**：

```js
[10, 9, 1].sort()
// → [ 1, 10, 9 ]    "10" < "9"！

[10, 9, 1].sort((a, b) => a - b)
// → [ 1, 9, 10 ]    从小到大
[10, 9, 1].sort((a, b) => b - a)
// → [ 10, 9, 1 ]    从大到小
```

比较函数返回：负数 → a 在前，正数 → b 在前。

不想改原数组：`toSorted()`、`toReversed()`（新版 JS）
或先复制 `[...a].sort(...)`。

### 其他常用

```js
[1, 2, 3].join("-")             // → '1-2-3'
[1, 2, 3].reverse()             // 反转（改原数组）
[1, 2, 3, 4].slice(1, 3)        // → [ 2, 3 ] 不改原数组
[1, [2, [3]]].flat(Infinity)    // → [ 1, 2, 3 ]
[1, 2].flatMap(x => [x, x * 10])// → [ 1, 10, 2, 20 ]
Array.from("abc")               // → [ 'a', 'b', 'c' ]
Array.from({ length: 3 }, (_, i) => i)
                                // → [ 0, 1, 2 ]
Array(3).fill(0)                // → [ 0, 0, 0 ]
```

### 解构

```js
const [a, b] = [1, 2];          // a=1, b=2
const [x, , z] = [1, 2, 3];     // 跳过第2个
const [h, ...rest] = [1, 2, 3]; // h=1, rest=[2,3]
[a2, b2] = [b2, a2];            // 交换（见下）
```

> 坑：交换写法前一行如果没分号，
> `[` 会被当成上一行的索引。所以养成写分号的习惯。

### 记住哪些会改原数组

- **会改**：`push pop shift unshift splice sort reverse`
- **不改**：`map filter slice concat flat find`

## 9. 对象

键值对的集合，JS 里无处不在。

```js
const user = {
  name: "Tom",
  age: 20,
  "favorite-color": "blue",   // 特殊键要加引号
};

user.name               // → 'Tom'    点语法
user["name"]            // → 'Tom'    括号语法
user["favorite-color"]  // → 'blue'   特殊键只能这样
const k = "age";
user[k]                 // → 20       键存在变量里时用括号

user.city = "北京";      // 新增
user.age = 21;          // 修改
delete user.city;       // 删除
"name" in user          // → true     判断键是否存在
```

### 遍历

```js
Object.keys(user)       // → [ 'name', 'age', ... ]
Object.values(user)
Object.entries({ a: 1, b: 2 })
// → [ [ 'a', 1 ], [ 'b', 2 ] ]

for (const [k, v] of Object.entries(user)) {
  console.log(k, v);
}
```

### 简写

```js
const name = "Tom", age = 20;
const u = { name, age };            // 键名=变量名时可省
// → { name: 'Tom', age: 20 }

const key = "score";
const o = { [key]: 90 };            // 计算属性名
// → { score: 90 }

const obj = {
  hello() { return "hi"; },         // 方法简写
};
```

### 解构

```js
const { name: n, age: a } = { name: "Tom", age: 20 };
// 取出并重命名 → n='Tom', a=20

const { city = "未知" } = {};       // 默认值
// → city = '未知'

const { addr: { zip } } = { addr: { zip: 100 } };
// 嵌套解构 → zip = 100

function show({ name, age }) {      // 参数里直接解构
  return `${name}:${age}`;
}
```

### 复制与合并（浅拷贝）

```js
const a = { x: 1, y: { z: 2 } };
const b = { ...a };           // 浅拷贝
b.x = 9;                      // a.x 不变
b.y.z = 99;                   // a.y.z 也变了！
```

只复制第一层，里层仍共享。要深拷贝：

```js
const c = structuredClone(a); // 完全独立
```

合并，后面的覆盖前面的：

```js
{ ...{ a: 1, b: 2 }, ...{ b: 3 } }
// → { a: 1, b: 3 }
```

不可变更新（React 等框架常用）：

```js
const state = { n: 1, tag: "x" };
const next = { ...state, n: state.n + 1 };
```

## 10. Set 与 Map

### Set：不重复的集合

```js
const s = new Set([1, 2, 2, 3]);
s.add(4);
s.has(2)       // → true
s.delete(1);
s.size         // → 3
[...s]         // → [ 2, 3, 4 ]  转回数组
[...new Set([1, 1, 2])]
// → [ 1, 2 ]   数组去重
```

### Map：键可以是任意类型的字典

```js
const m = new Map();
m.set("a", 1);
m.set({ id: 1 }, "对象也能当键");
m.get("a")     // → 1
m.has("a")     // → true
m.size
for (const [k, v] of m) console.log(k, v);
```

**普通对象 vs Map**：

- 键都是字符串、结构固定 → 对象
- 键是任意类型、经常增删、要保持顺序、要数个数 → Map

## 11. 类

```js
class Person {
  #secret = "私有";         // # 开头：真正的私有

  constructor(name, age) {  // 创建对象时调用
    this.name = name;
    this.age = age;
  }

  hello() {                 // 方法
    return `我是${this.name}`;
  }

  get info() {              // getter：像属性一样读
    return `${this.name}(${this.age})`;
  }

  static create(name) {     // 静态方法：属于类本身
    return new Person(name, 18);
  }
}

const p = new Person("Tom", 20);
p.hello()          // → '我是Tom'
p.info             // → 'Tom(20)'   不加括号
Person.create("Amy").age
// → 18
```

### 继承

```js
class Student extends Person {
  constructor(name, age, grade) {
    super(name, age);       // 必须先调用父类构造
    this.grade = grade;
  }
  hello() {                 // 重写
    return super.hello() + "，学生";
  }
}
new Student("Amy", 18, 3).hello();
// → '我是Amy，学生'
```

> 类只是语法糖，JS 底层是"原型链"。
> 初学阶段把它当普通的"类"用就行。

## 12. 异步（重点）

### 为什么需要异步

JS 是**单线程**：同一时刻只做一件事。
如果"等网络请求"也傻等，页面就卡死了。
所以：**耗时的事先交出去，做完再通知我**。

### 事件循环：执行顺序

```js
console.log(1);
setTimeout(() => console.log(2), 0);
Promise.resolve().then(() => console.log(3));
console.log(4);
// → 1 4 3 2
```

规则：

1. 先执行完**所有同步代码**（1、4）
2. 再执行 **Promise 的回调**（3，叫"微任务"）
3. 最后执行 **setTimeout 等定时器**（2，叫"宏任务"）

即使 `setTimeout` 写 0 毫秒，也要排在后面。

### 回调：最早的办法

```js
setTimeout(() => {
  console.log("1秒后");
  setTimeout(() => {
    console.log("再1秒后");   // 嵌套越来越深
  }, 1000);
}, 1000);
```

一层套一层，叫"回调地狱"。

### Promise：代表"将来才有的结果"

三种状态：**等待中 → 成功（fulfilled）/ 失败（rejected）**。

```js
const sleep = ms =>
  new Promise(resolve => setTimeout(resolve, ms));

sleep(100)
  .then(() => console.log("醒了"))     // 成功时
  .catch(e => console.log("出错", e))  // 失败时
  .finally(() => console.log("结束")); // 都会执行
```

### async / await：用同步的写法写异步

- `async` 函数**一定返回 Promise**
- `await` 只能在 async 函数（或模块顶层）里用，
  意思是"等这个 Promise 有结果再往下走"

```js
async function main() {
  console.log("开始");
  await sleep(100);        // 看起来像暂停
  console.log("100ms后");
  return "done";
}
main().then(console.log);
```

错误处理用 `try/catch`：

```js
async function load() {
  try {
    const res = await fetch("https://x.com/a.json");
    const data = await res.json();
    return data;
  } catch (e) {
    console.log("失败:", e.message);
  }
}
```

### 并行：Promise.all

**坑：`await` 一个个写是串行的，很慢。**

```js
// 串行：总共约 300ms
for (const n of [1, 2, 3]) {
  await task(n);              // 每个 100ms
}

// 并行：总共约 100ms
await Promise.all([1, 2, 3].map(task));
```

几个组合器：

```js
await Promise.all([a, b])        // 全成功才成功，一个失败就失败
await Promise.allSettled([a, b]) // 等全部结束，逐个给结果
await Promise.race([a, b])       // 谁先结束就用谁
await Promise.any([a, b])        // 谁先"成功"就用谁
```

### 坑：forEach 里的 await 不会被等待

```js
[1, 2].forEach(async n => {
  await sleep(100);
  console.log(n);
});
console.log("结束");
// → 结束 1 2    "结束"先出来了！
```

需要等待用 `for...of` 或 `Promise.all(arr.map(...))`。

## 13. 模块

把代码拆成多个文件，用 `export` 导出、`import` 导入。

```js
// math.js
export const PI = 3.14;
export function add(a, b) {
  return a + b;
}
export default function sub(a, b) {   // 默认导出（一个文件一个）
  return a - b;
}
```

```js
// main.js
import sub, { PI, add } from "./math.js";
import * as math from "./math.js";    // 全部导入
import { add as plus } from "./math.js";  // 改名

console.log(add(1, 2), sub(5, 3), PI);
```

Node 里想用 `import`，需要：

- 文件后缀用 `.mjs`，或
- `package.json` 里写 `"type": "module"`

老写法 `require()` / `module.exports` 属于 CommonJS，
看到别人的老代码认识即可。

模块顶层可以直接 `await`。

## 14. 错误处理

```js
try {
  JSON.parse("{坏的");          // 出错会"抛出"
  console.log("不会执行");
} catch (e) {
  console.log("出错了:", e.name);
  // → 出错了: SyntaxError
} finally {
  console.log("一定执行");
}
```

主动抛出：

```js
function age(n) {
  if (n < 0) throw new Error("年龄不能为负");
  return n;
}
try {
  age(-1);
} catch (e) {
  console.log(e.message);
  // → 年龄不能为负
}
```

建议：

- `throw` 时用 `new Error("...")`，别抛字符串
  （Error 带调用栈，方便排错）
- 不要写空的 `catch {}` 吞掉错误

自定义错误：

```js
class HttpError extends Error {
  constructor(status, msg) {
    super(msg);
    this.status = status;
  }
}
```

## 15. JSON 与常用内置

### JSON：对象和文本互转

```js
const text = JSON.stringify({ a: 1, b: [1, 2] });
// → '{"a":1,"b":[1,2]}'
JSON.parse(text);
// → { a: 1, b: [ 1, 2 ] }

JSON.stringify({ a: 1 }, null, 2);   // 缩进2格，好看
```

> `JSON.stringify` 会丢掉函数和 `undefined`。

### Math

```js
Math.max(1, 5, 3)     // → 5
Math.min(1, 5, 3)     // → 1
Math.round(2.5)       // → 3
Math.floor(2.9)       // → 2   向下取整
Math.ceil(2.1)        // → 3   向上取整
Math.random()         // 0 到 1 的随机小数
Math.floor(Math.random() * 6) + 1
                      // 1~6 的随机整数
(3.14159).toFixed(2)  // → '3.14'  注意是字符串
```

### 日期

```js
const now = new Date();
now.getFullYear();
Date.now();           // 当前毫秒时间戳
now.toISOString();    // '2026-12-08T10:00:00.000Z'
```

---

# 第二部分：TypeScript

## 16. TS 是什么

**TypeScript = JavaScript + 类型标注。**

- 写代码时，编辑器和编译器帮你**提前**找出类型错误
- 编译后**类型全部被擦除**，变成普通 JS 运行
- 所以 TS 不会让程序更快，作用是**少出错、好维护、提示更智能**

```ts
function add(a: number, b: number): number {
  return a + b;
}
add(1, 2);        // 正确
// add(1, "2");   // ❌ 编译报错：string 不能给 number
```

JS 里 `add(1, "2")` 会得到 `"12"`，运行时才发现问题；
TS 在你**敲完这行**就报红。

### 怎么运行 TS

```bash
npm install -D typescript
npx tsc hello.ts        # 编译成 hello.js
node hello.js

npx tsx hello.ts        # 方便：直接运行（需 tsx）
node hello.ts           # Node 24 可直接运行
                        # 但只支持"可擦除"的语法
```

"可擦除"指删掉类型后仍是合法 JS。
**不支持**的有：`enum`、构造函数的参数属性
（第 22 章）等。遇到时改用 `npx tsx` 或先 `tsc` 编译。

> 记住：类型只在**写代码时**起作用，
> 运行时一切都是 JS。

## 17. 基础类型注解

### 写法：变量名后面加 `: 类型`

```ts
let age: number = 20;
let name: string = "Tom";
let ok: boolean = true;
let big: bigint = 10n;
```

### 类型推断：能推断出来的不用写

```ts
let n = 5;          // 自动推断为 number
// n = "a";         // ❌ 不能再赋字符串

const s = "hi";     // 推断为字面量类型 "hi"
```

> 经验：**变量让它推断，函数参数必须写**。

### 数组与元组

```ts
const nums: number[] = [1, 2, 3];
const names: Array<string> = ["a", "b"];   // 等价写法

// 元组：固定长度、每一项类型固定
const pair: [string, number] = ["Tom", 20];
pair[0];     // string
pair[1];     // number
```

### 对象类型

```ts
const user: { name: string; age: number } = {
  name: "Tom",
  age: 20,
};

// 可选属性 ?，只读属性 readonly
const p: { id: number; nick?: string } = { id: 1 };
```

### 函数的参数和返回值

```ts
function greet(name: string): string {
  return `你好, ${name}`;
}

const sq = (x: number): number => x * x;

function log(msg: string): void {   // 没有返回值
  console.log(msg);
}
```

### 特殊类型

```ts
let a: any;       // 关掉检查，什么都能做（尽量别用）
let u: unknown;   // 未知类型，用之前必须先检查（推荐）
let nn: null = null;
let un: undefined = undefined;

function fail(msg: string): never {  // 永远不会返回
  throw new Error(msg);
}
```

- `any`：**放弃**类型检查（等于退回 JS）
- `unknown`：**保留**检查，更安全（见第 25 章）
- `never`：不可能出现的值

## 18. interface 与 type

给对象的"形状"起名字。

```ts
interface User {
  id: number;
  name: string;
  age?: number;          // 可选
  readonly createdAt: Date;  // 只读，不能改
}

const u: User = {
  id: 1,
  name: "Tom",
  createdAt: new Date(),
};
// u.createdAt = new Date();   // ❌ 只读
// u.email = "x";              // ❌ 没有这个属性
```

### 继承

```ts
interface Admin extends User {
  level: number;
}
```

### type：类型别名

```ts
type ID = number | string;      // 联合类型
type Point = { x: number; y: number };
type Fn = (a: number) => number;  // 函数类型
```

### interface 和 type 怎么选

- 描述**对象/类的形状** → `interface`（可 extends）
- 联合、元组、函数、组合 → `type`
- 实在拿不准：都用 `type` 也没问题

### 索引签名：键不固定的对象

```ts
interface Scores {
  [name: string]: number;
}
const s: Scores = { tom: 90, amy: 95 };
// 或者简写
const s2: Record<string, number> = { tom: 90 };
```

## 19. 联合类型与类型收窄

### 联合类型：可以是几种之一

```ts
let id: number | string;
id = 1;
id = "abc";
// id = true;     // ❌

function show(x: number | string) {
  // x.toFixed(2);   // ❌ string 没有 toFixed
}
```

### 字面量类型：值本身就是类型

```ts
type Dir = "up" | "down" | "left" | "right";
let d: Dir = "up";
// d = "north";    // ❌ 拼错立刻报错
```

字面量联合是 TS 最实用的功能之一，
可以代替枚举（见第 23 章）。

### 类型收窄：用检查缩小范围

联合类型的值，用之前要**先判断**，
TS 会在判断后的代码块里自动"收窄"类型：

```ts
function f(x: number | string) {
  if (typeof x === "number") {
    return x.toFixed(1);       // 这里 x 是 number
  }
  return x.toUpperCase();      // 这里 x 是 string
}
```

常用的收窄方式：

```ts
typeof x === "string"       // 原始类型
x instanceof Date           // 类的实例
"name" in obj               // 对象有没有某个属性
Array.isArray(x)            // 数组
x !== null && x !== undefined
```

### 可辨识联合（强烈推荐）

每个成员带一个**相同名字的字面量字段**当"标签"：

```ts
type Shape =
  | { kind: "circle"; r: number }
  | { kind: "rect"; w: number; h: number };

function area(s: Shape): number {
  if (s.kind === "circle") {
    return Math.PI * s.r ** 2;   // 这里 s 是 circle
  }
  return s.w * s.h;              // 这里 s 是 rect
}
```

### 自定义类型守卫

```ts
function isString(x: unknown): x is string {
  return typeof x === "string";
}
// 返回 true 时，TS 就认为 x 是 string
```

### 严格空值检查

开启 `strict` 后，`null`/`undefined` 不能随便赋给别的类型：

```ts
let s: string = "a";
// s = null;                // ❌

function size(t: string | null) {   // 要明确写出可能为 null
  // return t.length;       // ❌ t 可能是 null
  return t?.length;         // 用 ?. 安全访问
}
```

## 20. 泛型

### 为什么需要

写一个"原样返回"的函数，参数类型不确定：

```ts
function id1(x: any): any {   // 丢掉了类型信息
  return x;
}
id1("a").toFixed();           // 不报错，运行时才崩
```

泛型 = **把类型也变成参数**：

```ts
function id<T>(x: T): T {
  return x;
}
id(5);        // T 推断为 number，返回 number
id("a");      // T 推断为 string，返回 string
id<boolean>(true);   // 也可以手动指定
```

`T` 只是名字（Type 的缩写），像函数参数一样。

### 泛型约束

用 `extends` 限制 T 必须满足什么：

```ts
function len<T extends { length: number }>(x: T) {
  return x.length;
}
len("abc");         // 3
len([1, 2]);        // 2
// len(5);          // ❌ number 没有 length
```

### keyof：取出所有键

```ts
interface User { name: string; age: number }
type K = keyof User;      // "name" | "age"

function get<T, K extends keyof T>(o: T, k: K): T[K] {
  return o[k];
}
get({ name: "Tom", age: 20 }, "age");   // number
```

### 泛型接口与泛型类型

```ts
interface Box<T> {
  value: T;
}
const b: Box<number> = { value: 1 };

type Pair<A, B = A> = [A, B];       // 可以有默认类型
const p: Pair<string> = ["a", "b"];
```

### 泛型类

```ts
class Stack<T> {
  private items: T[] = [];
  push(x: T) { this.items.push(x); }
  pop(): T | undefined { return this.items.pop(); }
}
const s = new Stack<number>();
s.push(1);
// s.push("a");     // ❌
```

> 经验：先写具体类型，重复出现了再抽成泛型。

## 21. 函数类型

```ts
// 可选参数 ?（必须放在必选参数后面）
function hi(name: string, greeting?: string) {
  return `${greeting ?? "你好"}, ${name}`;
}

// 默认参数（类型自动推断）
function hi2(name: string, greeting = "你好") {
  return `${greeting}, ${name}`;
}

// 剩余参数
function sum(...nums: number[]): number {
  return nums.reduce((a, b) => a + b, 0);
}
```

给"函数本身"写类型：

```ts
type Op = (a: number, b: number) => number;

const add: Op = (a, b) => a + b;   // 参数类型自动推断
const sub: Op = (a, b) => a - b;

function calc(f: Op, x: number, y: number) {
  return f(x, y);
}
```

回调参数：

```ts
function each<T>(xs: T[], fn: (x: T, i: number) => void) {
  for (let i = 0; i < xs.length; i++) fn(xs[i], i);
}
each(["a", "b"], (x, i) => console.log(i, x));
// x 自动推断为 string
```

返回 Promise 的类型：

```ts
async function load(): Promise<string> {
  return "data";
}
```

## 22. TS 中的类

```ts
class Person {
  public name: string;          // 默认就是 public
  private secret = "x";         // 只能在类内部访问
  protected age: number;        // 类内部 + 子类
  readonly id: number;          // 只读

  constructor(name: string, age: number, id: number) {
    this.name = name;
    this.age = age;
    this.id = id;
  }
}
```

### 参数属性：一行顶四行

构造函数参数前加修饰符，自动声明并赋值：

```ts
class Person2 {
  constructor(
    public name: string,
    private age: number,
    readonly id: number,
  ) {}
}
const p = new Person2("Tom", 20, 1);
p.name;      // 'Tom'
// p.age;    // ❌ private
```

> 注意：参数属性不是"可擦除"语法，
> `node file.ts` 直接运行会报错，需要 `tsx` 或先编译。

### implements：保证类遵守接口

```ts
interface Flyable {
  fly(): string;
}
class Bird implements Flyable {
  fly() { return "飞"; }
}
```

### abstract：抽象类

```ts
abstract class Animal {
  abstract sound(): string;     // 子类必须实现
  intro() { return `我会${this.sound()}`; }
}
class Dog extends Animal {
  sound() { return "汪"; }
}
// new Animal();                // ❌ 抽象类不能实例化
```

> `private` 只是**编译期**检查，运行时仍能访问；
> 想要运行时也私有，用 JS 的 `#name`。

## 23. 枚举的替代：as const

TS 有 `enum`，但它会生成额外的运行代码，
现在更推荐**字面量联合**或 **`as const`**。

### 字面量联合（最简单）

```ts
type Status = "idle" | "loading" | "done";
```

### as const：把对象/数组"冻结"成最精确的类型

```ts
const Status = {
  Idle: "idle",
  Loading: "loading",
  Done: "done",
} as const;
// 类型：{ readonly Idle: "idle"; ... }

type Status = (typeof Status)[keyof typeof Status];
// → "idle" | "loading" | "done"

const s: Status = Status.Idle;   // 既有值，又有类型
```

一个名字同时当"值"和"类型"用，是允许的。

数组同理：

```ts
const COLORS = ["red", "green"] as const;
type Color = (typeof COLORS)[number];
// → "red" | "green"
```

读法：`typeof COLORS` 取变量的类型，
`[number]` 取"任意下标的元素类型"。

## 24. 工具类型

TS 内置的"类型变换函数"：

```ts
interface User {
  id: number;
  name: string;
  age: number;
}

Partial<User>         // 所有属性变可选
Required<User>        // 所有属性变必选
Readonly<User>        // 所有属性变只读
Pick<User, "id" | "name">    // 只挑这几个
Omit<User, "age">            // 去掉这个
Record<string, number>       // 键值类型固定的对象
```

最常见的用法——更新对象：

```ts
function update(u: User, patch: Partial<User>): User {
  return { ...u, ...patch };
}
update(user, { age: 21 });    // 只传要改的
```

针对函数：

```ts
function make(a: string, b = 1) {
  return { a, b };
}
type R = ReturnType<typeof make>;
// → { a: string; b: number }
type P = Parameters<typeof make>;
// → [a: string, b?: number]
```

其他：

```ts
NonNullable<string | null>        // → string
Awaited<Promise<number>>          // → number
Exclude<"a" | "b", "a">           // → "b"
Extract<"a" | "b", "a">           // → "a"
```

### 映射类型：自己写"变换"

```ts
type MyPartial<T> = { [K in keyof T]?: T[K] };
//                    遍历 T 的每个键 K，加上 ?
```

读法：`for K in keyof T` → 生成同名属性。
内置工具类型本质上都是这样写出来的。

## 25. 类型断言与 unknown

### as：告诉 TS "我比你清楚"

```ts
const el = document.getElementById("a") as HTMLInputElement;
const n = JSON.parse("5") as number;
```

> `as` **不会做任何转换**，只是让编译器闭嘴。
> 说错了，运行时照样出错。尽量少用。

### 非空断言 !

```ts
const x: string | null = getValue();
x!.length;       // 保证 x 不是 null（有风险）
```

更安全的写法：`x?.length` 或先判断。

### unknown：安全版的 any

```ts
function parse(x: unknown): string {
  // x.toUpperCase();          // ❌ 还不知道是什么
  if (typeof x === "string") {
    return x.toUpperCase();    // 检查后才能用
  }
  return String(x);
}
```

处理外部数据（接口返回、JSON）时，
先当成 `unknown`，检查通过再使用。

### satisfies：检查符合，但保留精确类型

```ts
const cfg = {
  port: 8080,
  host: "localhost",
} satisfies Record<string, string | number>;

cfg.port.toFixed(0);       // 仍然知道 port 是 number
```

如果写成 `const cfg: Record<string, string | number>`，
`cfg.port` 就变成 `string | number`，用不了 `toFixed`。

## 26. tsconfig 与命令

`tsconfig.json` 是 TS 的配置文件：

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "strict": true,
    "outDir": "dist",
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

- `strict: true`：**一定要开**，开启全部严格检查
- `target`：编译成哪个版本的 JS
- `outDir`：编译结果放哪里

常用命令：

```bash
node --version
npm init -y                  # 创建 package.json
npm install -D typescript    # 安装 TS
npx tsc --init               # 生成 tsconfig.json
npx tsc                      # 按配置编译
npx tsc --noEmit             # 只检查类型，不输出
npx tsc -w                   # 监听，保存即检查
npm install lodash           # 安装依赖
npm install -D @types/node   # 安装类型声明
```

`@types/xxx` 是给没有类型的 JS 库补的类型声明。

---

# 第三部分

## 27. 巧妙组合（重点）

每个例子都只用前面学过的语法，
但组合起来会有"原来还能这样"的感觉。
JS 的保存为 `.mjs`，用 `node 文件名` 运行。
TS 的保存为 `.mts`，先 `npx tsc --noEmit` 检查，
再 `node 文件名` 运行。

### JS 组合

#### 1）去重 + 词频

```js
const a = [3, 1, 3, 2, 1];
console.log([...new Set(a)]);
// → [ 3, 1, 2 ]

const words = "to be or not to be".split(" ");
const cnt = {};
for (const w of words) {
  cnt[w] = (cnt[w] ?? 0) + 1;
}
console.log(cnt);
// → { to: 2, be: 2, or: 1, not: 1 }
```

启发：`Set` 去重一行搞定；
`(cnt[w] ?? 0) + 1` 处理"第一次出现"，不用先判断。

#### 2）斐波那契：解构交换

```js
let [a, b] = [0, 1];
const out = [];
for (let i = 0; i < 10; i++) {
  out.push(a);
  [a, b] = [b, a + b];
}
console.log(out.join(" "));
// → 0 1 1 2 3 5 8 13 21 34
```

启发：`[a, b] = [b, a + b]` 右边先算完，
再一起赋值，不需要临时变量。

#### 3）对象查表代替 switch

```js
const ops = {
  "+": (a, b) => a + b,
  "-": (a, b) => a - b,
  "*": (a, b) => a * b,
};
const calc = (a, op, b) =>
  ops[op]?.(a, b) ?? "不支持";

console.log(calc(6, "+", 3), calc(6, "*", 3));
console.log(calc(6, "/", 3));
// → 9 18
// → 不支持
```

启发：函数是值，能放进对象。
`ops[op]?.()`：没有这个运算就不调用；
`?? "不支持"` 兜底。结果是 `0` 也不会被误伤。

#### 4）转置与旋转矩阵

```js
const m = [[1, 2, 3], [4, 5, 6]];
const T = m[0].map((_, i) => m.map(r => r[i]));
console.log(T);
// → [ [ 1, 4 ], [ 2, 5 ], [ 3, 6 ] ]

const rot = T.map(r => r.reverse());
console.log(rot);
// → [ [ 4, 1 ], [ 5, 2 ], [ 6, 3 ] ]
```

启发：转置 = "每一列变成一行"；
再把每行反转，就是顺时针旋转 90°。
`_` 表示"这个参数我不用"。

#### 5）生成序列

```js
console.log(Array.from({ length: 5 }, (_, i) => i * i));
// → [ 0, 1, 4, 9, 16 ]
console.log([...Array(3).keys()]);
// → [ 0, 1, 2 ]
```

启发：JS 没有 `range()`，
`Array.from({ length: n }, 函数)` 就是它。

#### 6）一个 reduce 完成分组

```js
const words = ["go", "is", "fun", "and", "fast"];
const group = words.reduce((acc, w) => {
  (acc[w.length] ??= []).push(w);
  return acc;
}, {});
console.log(group);
// → { '2': [ 'go', 'is' ], '3': [ 'fun', 'and' ], '4': [ 'fast' ] }
```

启发：`??=` 让"第一次出现就先建空数组"变成一个小括号，
括号里整体就是那个数组，可以直接 `.push`。

#### 7）多级排序：用 || 串联

```js
const stu = [
  { n: "Tom", s: 90 },
  { n: "Amy", s: 95 },
  { n: "Bob", s: 90 },
];
stu.sort((a, b) =>
  b.s - a.s || a.n.localeCompare(b.n));
console.log(stu.map(x => x.n).join(" "));
// → Amy Bob Tom
```

启发：分数相同时 `b.s - a.s` 是 `0`（假），
`||` 就继续比较名字。先比主要的，相同再比次要的。

#### 8）pipe：把小函数串成流水线

```js
const pipe = (...fns) => x =>
  fns.reduce((v, f) => f(v), x);

const slug = pipe(
  s => s.trim(),
  s => s.toLowerCase(),
  s => s.replaceAll(" ", "-"),
);
console.log(slug("  Hello Big World "));
// → hello-big-world
```

启发：`reduce` 的"累计值"可以是任何东西，
这里每一步都把上一步的结果交给下一个函数。

#### 9）闭包缓存：让递归飞起来

```js
const memo = fn => {
  const cache = new Map();
  return n => {
    if (!cache.has(n)) cache.set(n, fn(n));
    return cache.get(n);
  };
};
const fib = memo(n =>
  n < 2 ? n : fib(n - 1) + fib(n - 2));
console.log(fib(50));
// → 12586269025
```

启发：没有缓存，`fib(50)` 要算几十亿次；
包一层 `memo` 就是瞬间。`cache` 被闭包藏起来，外部碰不到。

#### 10）Promise.all：并行 vs 串行

```js
const sleep = ms =>
  new Promise(r => setTimeout(r, ms));
const task = async n => {
  await sleep(100);
  return n * 2;
};
const round = ms => Math.round(ms / 100) * 100;

let t = Date.now();
for (const n of [1, 2, 3]) await task(n);
console.log("串行", round(Date.now() - t));
// → 串行 300

t = Date.now();
const r = await Promise.all([1, 2, 3].map(task));
console.log("并行", round(Date.now() - t), r);
// → 并行 100 [ 2, 4, 6 ]
```

启发：`map(task)` 一次性启动 3 个任务（它们同时在等），
`Promise.all` 再统一等结果。

#### 11）Promise.race：三行实现超时

```js
const sleep = ms =>
  new Promise(r => setTimeout(r, ms));
const timeout = (p, ms) => Promise.race([
  p,
  new Promise((_, rej) =>
    setTimeout(() => rej(new Error("超时")), ms)),
]);

try {
  await timeout(sleep(200), 50);
} catch (e) {
  console.log(e.message);
}
// → 超时
```

启发：谁先结束用谁。把"真正的任务"和"一个定时炸弹"
放在一起赛跑，就是超时控制。

#### 12）生成器：无限序列只取一段

```js
function* fib() {
  let [a, b] = [0, 1];
  while (true) {        // 死循环也没事
    yield a;            // 交出一个值，然后暂停
    [a, b] = [b, a + b];
  }
}
function take(n, it) {
  const out = [];
  for (const x of it) {
    out.push(x);
    if (out.length === n) break;
  }
  return out;
}
console.log(take(8, fib()).join(" "));
// → 0 1 1 2 3 5 8 13
```

启发：`function*` + `yield` 让函数能"暂停"，
用多少算多少，所以能表示"无限"。

#### 13）解构参数：当"命名参数"用

```js
function createUser({ name, age = 18, role = "user" } = {}) {
  return `${name}/${age}/${role}`;
}
console.log(createUser({ name: "Tom", role: "admin" }));
// → Tom/18/admin
```

启发：调用时看得清每个值是什么，
顺序随意，缺的用默认值。参数很多时比位置参数好读得多。

#### 14）Object.entries 变换对象

```js
const price = { apple: 3, pear: 5 };

const doubled = Object.fromEntries(
  Object.entries(price).map(([k, v]) => [k, v * 2])
);
console.log(doubled);
// → { apple: 6, pear: 10 }

const flip = Object.fromEntries(
  Object.entries(price).map(([k, v]) => [v, k])
);
console.log(flip);
// → { '3': 'apple', '5': 'pear' }
```

启发：对象 → 数组（`entries`）→ 用数组的全套方法处理
→ 再变回对象（`fromEntries`）。

#### 15）Proxy：不存在的键返回默认值

```js
const withDefault = (obj, def) =>
  new Proxy(obj, {
    get: (t, k) => (k in t ? t[k] : def),
  });

const score = withDefault({ tom: 90 }, 0);
console.log(score.tom, score.amy);
// → 90 0
```

启发：`Proxy` 能"拦截"对象的读取，
是 Vue 3 等框架实现响应式的基础。

#### 16）几个一行小技巧

```js
console.log([0, 1, "", "a", null, 2].filter(Boolean));
// → [ 1, 'a', 2 ]            一行去掉所有假值

console.log([1, 5, 8, 3, 9].filter(n => n > 4).length);
// → 3                        数有几个满足

console.log([..."上海自来水来自海上"].reverse().join("") === "上海自来水来自海上");
// → true                     回文判断

console.log(Math.max(...[3, 9, 5]));
// → 9                        展开传参
```

启发：`Boolean` 本身就是个函数，
可以直接传给 `filter`。

#### 17）FizzBuzz：字符串拼接 + ||

```js
const res = Array.from({ length: 15 }, (_, k) => {
  const i = k + 1;
  return (i % 3 ? "" : "Fizz")
       + (i % 5 ? "" : "Buzz") || i;
});
console.log(res.join(" "));
// → 1 2 Fizz 4 Buzz Fizz 7 8 Fizz Buzz 11 Fizz 13 14 FizzBuzz
```

启发：`i % 3` 为 0 是假；两段都是空串时，
`||` 取后面的数字 `i`。

#### 18）事件循环小测验

```js
console.log("A");
setTimeout(() => console.log("B"), 0);
Promise.resolve().then(() => console.log("C"));
(async () => {
  console.log("D");
  await null;
  console.log("E");
})();
console.log("F");
// → A D F C E B
```

解释：

1. 同步代码：A、D（async 函数里 `await` 之前是同步的）、F
2. 微任务：C、E（`await` 之后的部分等同于 `.then`）
3. 宏任务：B

### TS 组合

#### 1）字面量联合 + 穷尽检查

```ts
type Light = "red" | "yellow" | "green";

function next(l: Light): Light {
  switch (l) {
    case "red": return "green";
    case "green": return "yellow";
    case "yellow": return "red";
    default: {
      const _x: never = l;
      return _x;
    }
  }
}
console.log(next("red"));
// → green
```

启发：如果以后给 `Light` 新增了 `"blue"`，
却忘了写 `case "blue"`，`default` 里的 `l` 就不再是 `never`，
**编译立刻报错**。编译器帮你检查有没有漏情况。

#### 2）可辨识联合：一个标签，类型自动对号入座

```ts
type Shape =
  | { kind: "circle"; r: number }
  | { kind: "rect"; w: number; h: number };

const area = (s: Shape): number =>
  s.kind === "circle"
    ? Math.PI * s.r ** 2
    : s.w * s.h;

console.log(area({ kind: "circle", r: 2 }).toFixed(2));
console.log(area({ kind: "rect", w: 2, h: 3 }));
// → 12.57
// → 6
```

启发：判断 `kind` 之后，TS 自动知道该用 `r` 还是 `w/h`，
写错字段名当场报错。

#### 3）keyof：不会写错的取属性

```ts
function get<T, K extends keyof T>(o: T, k: K): T[K] {
  return o[k];
}
const u = { name: "Tom", age: 20 };
const n = get(u, "name");   // string
const a = get(u, "age");    // number
// get(u, "email");         // ❌ 没有这个键
console.log(n, a);
// → Tom 20
```

启发：返回类型 `T[K]` 随你传入的键**自动变化**，
这是 JS 里做不到的。

#### 4）as const：一份数据，值和类型同时拥有

```ts
const COLORS = ["red", "green", "blue"] as const;
type Color = (typeof COLORS)[number];
// → "red" | "green" | "blue"

const isColor = (s: string): s is Color =>
  (COLORS as readonly string[]).includes(s);

console.log(isColor("red"), isColor("pink"));
// → true false
```

启发：以后加颜色，只改数组一处，
类型、检查函数自动同步，不会"改了一处忘了另一处"。

#### 5）Result 类型：用类型代替 try/catch

```ts
type Result<T> =
  | { ok: true; value: T }
  | { ok: false; error: string };

function safeParse(s: string): Result<unknown> {
  try {
    return { ok: true, value: JSON.parse(s) };
  } catch {
    return { ok: false, error: "不是合法 JSON" };
  }
}

for (const s of ['{"a":1}', "{坏"]) {
  const r = safeParse(s);
  console.log(r.ok ? r.value : r.error);
}
// → { a: 1 }
// → 不是合法 JSON
```

启发：返回值里带着"成没成功"，
`r.ok` 判断之后，TS 自动知道取 `value` 还是 `error`，
调用者想忘记处理失败都难。

#### 6）自己写映射类型

```ts
interface User { name: string; age: number }

type MyPartial<T> = { [K in keyof T]?: T[K] };
type MyReadonly<T> = { readonly [K in keyof T]: T[K] };

const update = (u: User, p: MyPartial<User>): User =>
  ({ ...u, ...p });

const frozen: MyReadonly<User> = { name: "Tom", age: 20 };
// frozen.age = 21;         // ❌ 只读
console.log(update(frozen, { age: 21 }));
// → { name: 'Tom', age: 21 }
```

启发：`[K in keyof T]` 就是"类型层面的 for 循环"，
遍历每个键，决定怎么变换。

#### 7）从函数反推类型：不重复写

```ts
const makeUser = (name: string, age = 18) =>
  ({ name, age });

type User = ReturnType<typeof makeUser>;
type Args = Parameters<typeof makeUser>;

const u: User = makeUser("Tom");
const args: Args = ["Amy", 20];
console.log(u, makeUser(...args));
// → { name: 'Tom', age: 18 } { name: 'Amy', age: 20 }
```

启发：函数改了，`User`、`Args` 跟着自动变，
不用手写一份再去同步。

#### 8）模板字面量类型：拼出类型

```ts
type Evt = "click" | "focus";
type Handler = `on${Capitalize<Evt>}`;
// → "onClick" | "onFocus"

const h: Record<Handler, () => void> = {
  onClick: () => console.log("点击"),
  onFocus: () => console.log("聚焦"),
};
h.onClick();
// → 点击
```

启发：类型也能像字符串一样拼接。
`Record<Handler, ...>` 要求每个键都必须出现，漏写会报错。

#### 9）satisfies：既检查、又保留细节

```ts
const cfg = {
  port: 8080,
  host: "localhost",
} satisfies Record<string, string | number>;

console.log(cfg.port.toFixed(1), cfg.host.toUpperCase());
// → 8080.0 LOCALHOST
```

启发：如果写成 `const cfg: Record<...> = ...`，
`cfg.port` 会退化成 `string | number`，调不了 `toFixed`。
`satisfies` 只检查，不改变推断出的精确类型。

#### 10）链式调用：方法返回 this

```ts
class Stack<T> {
  private items: T[] = [];
  push(x: T): this {
    this.items.push(x);
    return this;
  }
  pop(): T | undefined {
    return this.items.pop();
  }
  get size() {
    return this.items.length;
  }
}

const s = new Stack<number>().push(1).push(2).push(3);
console.log(s.size, s.pop());
// → 3 3
```

启发：返回 `this` 就能连续 `.push().push()`；
泛型 `T` 保证只能放同一种类型。

#### 11）泛型 groupBy：键的类型也被推断出来

```ts
function groupBy<T, K extends PropertyKey>(
  xs: T[],
  f: (x: T) => K,
): Record<K, T[]> {
  const out = {} as Record<K, T[]>;
  for (const x of xs) (out[f(x)] ??= []).push(x);
  return out;
}

const g = groupBy([1, 2, 3, 4, 5], n =>
  n % 2 ? "odd" : "even");
console.log(g);
// → { odd: [ 1, 3, 5 ], even: [ 2, 4 ] }
```

启发：`g` 的类型是 `Record<"odd" | "even", number[]>`，
所以 `g.odd` 有提示，`g.other` 会报错。
`PropertyKey` 表示"能当对象键的类型"（string/number/symbol）。

#### 12）用类型挡住"传错参数"

```ts
type Meters = number & { __unit: "m" };
type Seconds = number & { __unit: "s" };

const m = (n: number) => n as Meters;
const s = (n: number) => n as Seconds;

const speed = (d: Meters, t: Seconds) => d / t;

console.log(speed(m(100), s(10)));
// speed(s(10), m(100));   // ❌ 单位传反了，编译报错
// → 10
```

启发：运行时它们都是普通数字，
类型上却被"贴了标签"，两种单位不能混用。
这叫"品牌类型"，零运行成本。

### 小结：这些技巧背后的几个"套路"

1. **数据驱动**：对象/数组表示规则，代替一长串 `if/switch`
2. **函数是值**：放进对象、当参数、串成流水线
3. **解构 + 展开**：交换、合并、命名参数、转置的万能工具
4. **`??` 与 `?.`**：优雅处理"可能没有"
5. **Promise 组合器**：`all`、`race` 解决并行与超时
6. **让类型帮你查错**：字面量联合、可辨识联合、`never`
   把"漏处理某种情况"变成编译错误
7. **一份数据、多处使用**：`as const`、`ReturnType`、`keyof`
   让类型跟着数据走，不用手动同步
8. **一句话写不清楚，就拆开写**
