# C++ `vector`、`set`、`string` 复习笔记

本文以 C++11 及以上为主；标有 C++20 的接口需要使用 C++20 或更新标准。

## 1. 头文件与基本概念

```cpp
#include <iostream>
#include <vector>
#include <set>
#include <string>
#include <algorithm>
#include <cstddef>  // std::size_t

using namespace std;
```

| 类型 | 作用 | 顺序与重复 | 能否用 `[]` |
|---|---|---|---|
| `vector<T>` | 可动态增长的连续序列 | 保留插入顺序，允许重复 | 可以 |
| `set<T>` | 集合 | 默认排序，自动去重 | 不可以 |
| `string` | 字符序列 | 保留字符顺序，允许重复字符 | 可以 |

`vector` 和 `set` 是模板，元素类型写在尖括号中，例如 `vector<int>`；`string` 是表示字符字符串的标准类型。

## 2. 括号分别做什么

### 圆括号 `()`

常见于函数调用、构造对象和条件表达式：

```cpp
v.push_back(3);       // 调用函数
vector<int> v(4, 7);  // 构造：4 个值为 7 的元素
if (v.size() > 0) { } // 条件
```

### 方括号 `[]`

常见于下标访问，以及 lambda 表达式的捕获列表：

```cpp
int x = v[0];                    // 下标访问
auto print = [&v]() { cout << v.size(); }; // 捕获 v
```

`vector` 和 `string` 可以下标访问；`set` 不支持下标，因为它不是按整数位置存取的序列。

### 花括号 `{}`

常见于代码块和列表初始化：

```cpp
vector<int> v{2, 4, 6}; // 列表初始化
if (true) {
    cout << "代码块";
}
```

### 尖括号 `<>`

用于模板参数：

```cpp
vector<int> numbers;
set<string> names;
```

## 3. 花括号为什么会优先匹配初始化列表构造函数

如果一个类既有接受 `std::initializer_list<T>` 的构造函数，又有其他构造函数，使用非空花括号初始化时，编译器会优先尝试匹配初始化列表构造函数。它不是说所有场景下花括号都必定调用初始化列表：如果无法匹配，编译器还会考虑其他构造函数；空花括号等情形也可能选择默认构造函数。

`vector` 的典型区别：

```cpp
vector<int> a(3, 8); // 调用“数量、初始值”构造函数：{8, 8, 8}
vector<int> b{3, 8}; // 匹配初始化列表：{3, 8}

vector<int> c(3);    // 3 个 int，值初始化为 0
vector<int> d{3};    // 一个元素 3
vector<int> e{};     // 空 vector
```

选择写法时，先想清楚自己要表达的是“数量和填充值”，还是“这些具体元素”。如果要创建 N 个相同元素，使用圆括号通常更明确。

花括号还会阻止可能丢失数据的窄化转换：

```cpp
int n{3.5}; // 编译错误：可能丢失小数部分
int m(3.5); // 通常可编译，但会转换为 3
```

## 4. `vector`：动态数组

### 创建和访问

```cpp
vector<int> a;                 // 空 vector
vector<int> b(4);              // 4 个元素，值为 0
vector<int> c(4, 7);           // {7, 7, 7, 7}
vector<int> d{1, 2, 3};        // {1, 2, 3}

int first = d[0];              // 不检查越界
int checked = d.at(0);         // 越界时抛出 std::out_of_range
int front = d.front();
int back = d.back();
```

下标从 `0` 开始。访问 `front()` 或 `back()` 前，必须保证容器非空。

### 插入

```cpp
vector<int> v{10, 30};

v.push_back(40);                  // 末尾添加一个元素
v.emplace_back(50);               // 在末尾直接构造元素
v.insert(v.begin() + 1, 20);      // 在下标 1 前插入 20
v.insert(v.end(), 2, 99);         // 末尾插入两个 99
v.insert(v.begin(), {1, 2, 3});  // 在开头插入一组元素
```

`begin()` 指向第一个元素，`end()` 指向最后一个元素的后面；`end()` 不是可解引用的元素位置。插入位置必须是有效迭代器，或合法的 `end()`。

### 擦除

```cpp
vector<int> v{10, 20, 20, 30, 40};

v.pop_back();                         // 删除末尾元素；空 vector 上不能调用
v.erase(v.begin());                   // 删除第一个元素
v.erase(v.begin() + 1, v.begin() + 3); // 删除 [1, 3)，即下标 1、2
```

`erase(first, last)` 的范围是**左闭右开** `[first, last)`：包含 `first`，不包含 `last`。`erase` 会返回删除区间之后的迭代器；使用循环删除时应接住这个返回值：

```cpp
for (auto it = v.begin(); it != v.end(); ) {
    if (*it == 20) {
        it = v.erase(it); // 返回下一个仍有效的位置
    } else {
        ++it;
    }
}
```

删除所有符合条件的值：

```cpp
// C++11 到 C++17：erase-remove 惯用法
v.erase(remove(v.begin(), v.end(), 20), v.end());

// C++20 及以上
erase(v, 20);
```

`remove` 本身不会缩小容器；它把不删除的元素移到前面，并返回新的逻辑结尾，随后必须用 `erase` 删除尾部。

### 大小、遍历与容量

```cpp
v.size();       // 元素数量
v.empty();      // 是否为空
v.clear();      // 清空元素
v.resize(5);    // 改变元素数量
v.reserve(100); // 预留容量，不改变 size()
```

```cpp
for (size_t i = 0; i < v.size(); ++i) {
    cout << v[i] << ' ';
}

for (int value : v) {
    cout << value << ' ';
}
```

## 5. `size_t` 是什么

`size_t`（标准库中推荐写作 `std::size_t`）是一个**无符号整数类型**，用于表示对象大小、元素数量和下标等非负值。`vector::size()` 返回容器自己的大小类型，通常与 `size_t` 相同或兼容，但不应假设它一定是某个具体的整数类型。

```cpp
for (size_t i = 0; i < v.size(); ++i) {
    cout << v[i] << ' ';
}
```

这里 `i` 是无符号整数，适合表示从 `0` 到 `v.size() - 1` 的下标。可显式写成容器提供的类型：

```cpp
for (vector<int>::size_type i = 0; i < v.size(); ++i) {
    cout << v[i] << ' ';
}
```

注意无符号数不能表示负数：例如 `size_t i = 0; --i;` 会变成很大的正数，而不是 `-1`。对通常的正向遍历，`i < v.size()` 是合适的条件；不要用 `i >= 0` 作为无符号循环的终止条件。需要倒序遍历时，可使用反向迭代器或谨慎处理边界。

## 6. `set`：有序、不重复的集合

### 创建和遍历

```cpp
set<int> s;
set<int> values{4, 1, 4, 2}; // 保存 1、2、4；自动排序并去重

for (int value : values) {
    cout << value << ' '; // 默认从小到大
}
```

### 插入

```cpp
auto result = values.insert(3);
// result.first 是指向元素的迭代器
// result.second 为 true 表示确实插入；false 表示原本已有该值

values.insert(3);       // 已存在时不增加重复项
values.emplace(5);      // 直接构造并插入
values.insert({6, 7});  // 插入多个值
```

默认的 `set<int>` 按升序排列。若需要降序：

```cpp
set<int, greater<int>> descending;
```

### 查找

```cpp
if (values.find(3) != values.end()) {
    cout << "存在";
}

values.count(3);         // set 中只可能返回 0 或 1
values.lower_bound(3);   // 第一个 >= 3 的元素
values.upper_bound(3);   // 第一个 > 3 的元素
```

### 擦除

```cpp
values.erase(3);                   // 按值删除；返回删除的元素数（0 或 1）
values.erase(values.begin());      // 按迭代器删除
values.erase(values.begin(), values.end()); // 删除范围 [first, last)
```

删除指定值时不需要先查找：

```cpp
if (values.erase(3) == 1) {
    cout << "原来存在 3，现已删除";
}
```

删除符合条件的元素：

```cpp
// C++11 到 C++17
for (auto it = values.begin(); it != values.end(); ) {
    if (*it % 2 == 0) {
        it = values.erase(it);
    } else {
        ++it;
    }
}

// C++20 及以上
erase_if(values, [](int x) { return x % 2 == 0; });
```

`set` 的元素是有序键，不能通过迭代器修改元素值；若要更改一个值，应先擦除旧值再插入新值。删除某个元素不会使其他元素的迭代器失效；被删除元素自己的迭代器除外。

如果需要保留重复值，使用 `multiset`；它同样有序，但允许同一个键出现多次。

## 7. `string`：字符串

### 创建、访问和拼接

```cpp
string s;
string a = "hello";
string b("hello");
string c(4, 'x'); // "xxxx"

char ch = a[1];   // 'e'；不检查越界
char safe = a.at(1);
a[0] = 'H';

a += " world";
a.push_back('!');
a.append(" more");
```

字符串长度是字符数量（`char` 元素数），不一定等于 UTF-8 文本中的“可见字符数”。

### 插入

```cpp
string s = "ace";

s.insert(1, "b");      // 在下标 1 前插入字符串，得到 "abce"
s.insert(2, 3, '!');   // 在下标 2 前插入 3 个 '!'，得到 "ab!!!ce"
s.push_back('?');      // 末尾添加一个字符
s.append("done");      // 末尾追加字符串
```

也可以用迭代器位置插入：

```cpp
s.insert(s.begin(), 'X'); // 在开头插入
```

### 擦除

```cpp
string s = "abcdef";

s.erase(2, 2);                  // 从下标 2 删除 2 个字符，得到 "abef"
s.erase(s.begin());             // 删除第一个字符
s.erase(s.begin(), s.begin()+2); // 删除前两个字符
s.pop_back();                   // 删除末尾字符；空字符串上不能调用
```

删掉所有指定字符：

```cpp
// C++11 到 C++17
s.erase(remove(s.begin(), s.end(), 'a'), s.end());

// C++20 及以上
erase(s, 'a');
```

其他常用操作：

```cpp
s.size();
s.empty();
s.clear();
s.substr(1, 3);        // 从下标 1 取最多 3 个字符
s.find("text");        // 找到时返回位置；没找到返回 string::npos
```

## 8. 迭代器和插入/擦除后的注意事项

- `vector` 和 `string` 的插入可能导致重新分配存储空间；发生重新分配时，原有迭代器、指针、引用都会失效。
- 即使没有重新分配，`vector` 在插入点及其之后的位置可能失效；擦除时，被擦除位置及其之后的位置会失效。
- `string` 修改内容后也不要依赖先前保存的迭代器、指针或引用；最稳妥的做法是在修改后重新获取它们。
- 擦除元素后，不要继续使用指向已删除元素或其他可能失效位置的旧迭代器；使用 `erase` 的返回值继续遍历。
- `set` 插入不会使已有元素的迭代器失效；删除只使被删除元素的迭代器失效。
- `insert` 主要是“在某位置添加”；`erase` 删除元素或一段范围。对 `vector` 和 `string`，在中间插入或删除还可能移动后续元素，通常比在末尾操作更费时。

## 9. 输入字符串

```cpp
string word;
cin >> word;       // 读到空白符为止

string line;
getline(cin, line); // 读取整行，包含空格
```

如果刚使用 `cin >>`，输入流里可能还留有换行符；接下来直接调用 `getline` 可能读到空行。可在读取整行前丢弃该换行符：

```cpp
#include <limits>

cin.ignore(numeric_limits<streamsize>::max(), '\n');
getline(cin, line);
```

## 10. 快速记忆

- `vector`：动态数组，有顺序、可重复、支持 `[]`；`push_back` 末尾添加，`insert` 指定位置添加，`erase` 删除。
- `set`：有序集合、自动去重、不支持 `[]`；`insert` 插入，`erase` 按值或迭代器删除，`find` 查找。
- `string`：字符序列，支持 `[]`；`+=`、`append` 追加，`insert` 插入，`erase` 删除。
- `()` 常表示“参数/数量”；`{}` 常表示“这些具体元素”，对容器二者可能有不同含义。
- `size()` 返回无符号大小类型；不要对 `size_t` 做“减到负数”的假设。
- `erase(first, last)` 的范围通常是左闭右开 `[first, last)`。
<!--stackedit_data:
eyJoaXN0b3J5IjpbLTkyMjY5MDE3OV19
-->