# C++ 查找、字符、`append` 与截取

本文配合 [01：vector、set、string 基础复习](01-cpp-vector-set-string.md) 阅读。

## 1. `vector` 查找元素

`vector` 没有 `.find()` 成员函数。对任意元素类型，可使用 `<algorithm>` 里的 `std::find`：

```cpp
#include <algorithm>
#include <vector>

vector<int> v{10, 20, 30};
int target = 20;
auto it = find(v.begin(), v.end(), target);

if (it != v.end()) {
    cout << "找到：" << *it;
} else {
    cout << "没找到";
}
```

`find(first, last, value)` 在 `[first, last)` 范围搜索，返回指向第一个匹配元素的迭代器；找不到时返回 `last`。如需位置：

```cpp
if (it != v.end()) {
    auto index = distance(v.begin(), it); // 0-based 位置
}
```

若只关心是否包含，可比较迭代器与 `end()`：

```cpp
bool contains = find(v.begin(), v.end(), target) != v.end();
```

`std::find` 对 vector 是线性查找，最坏需要检查每个元素，时间复杂度为 O(n)。截至 C++23，`vector` 没有 `.contains()` 成员；C++23 可用 `<algorithm>` 中的 `std::ranges::contains`，旧标准用上面的 `std::find` 写法。

## 2. `set` 查找和包含判断

`set` 有自己的成员查找函数：

```cpp
set<int> s{10, 20, 30};

auto it = s.find(20); // 找到时是指向元素的迭代器，没找到时等于 s.end()
bool found = it != s.end();
bool alsoFound = s.count(20) != 0;
```

C++20 起可以直接写：

```cpp
bool found20 = s.contains(20);
```

`set::find` 查找复杂度为 O(log n)。`set::count` 对普通 `set` 只返回 0 或 1；对允许重复值的 `multiset`，可能返回更大的数量。`multiset::find` 找到重复值中的一个匹配元素。

## 3. `string` 查找和包含判断

`string` 有成员函数 `.find()`，可以查找字符或子字符串。它返回匹配的起始下标；找不到时返回特殊值 `string::npos`，不要只依赖某个固定数字判断。

```cpp
string text = "C++ vector and string";

auto charPos = text.find('v');       // 查找一个字符
auto wordPos = text.find("string"); // 查找子字符串

if (wordPos != string::npos) {
    cout << "找到了，起始下标：" << wordPos;
}
```

判断是否包含：

```cpp
bool hasChar = text.find('v') != string::npos;
bool hasWord = text.find("string") != string::npos;
```

C++23 起，`string` 也提供 `.contains()`：

```cpp
bool hasWord23 = text.contains("string"); // C++23
```

也可以从指定下标开始查找：

```cpp
auto pos = text.find("t", 5); // 从下标 5 开始向后找
```

搜索从给定位置开始；若传入 `string::npos`，或该位置大于字符串长度，则不会找到匹配。`string::find` 找到的是第一个匹配位置。

## 4. 用 `char` 初始化 `vector`

如果要创建 4 个字符 `x`，使用单引号，因为单引号表示单个字符：

```cpp
vector<char> chars(4, 'x'); // {'x', 'x', 'x', 'x'}
```

下面则是一个包含四个字符元素的列表：

```cpp
vector<char> chars{'x', 'x', 'x', 'x'};
```

双引号表示字符串字面量，不是一个 `char`：

```cpp
"x" // C 风格字符串字面量，包含 'x' 和结尾的 '\0'
'x' // 一个 char 字符
```

所以 `vector<char> chars(4, "x");` 类型不匹配；要用 `vector<string>` 保存字符串，或用 `vector<char>` 保存字符。

### 单引号和双引号速记

- `'A'`：一个字符，类型是字符类型（普通窄字符通常是 `char`）。适用于 `char` 变量、`vector<char>` 元素、字符比较，例如 `c == 'x'`。
- `"hello"`：字符串字面量，适用于初始化/追加 `std::string`，例如 `string name = "hello"`。
- `string` 中一个字符仍用单引号：`string s = "cat"; s[0] = 'b';`
- `char` 数组的双引号初始化是 C 风格字符串，例如 `char word[] = "cat";`，数组还会包含末尾的空字符 `\0`。这和 `vector<char>` 的元素列表不是同一种初始化。

## 5. `string::append()` 怎么用

`append` 把内容加到字符串末尾，并返回对原字符串的引用，因此可以连续追加。常见用法：

```cpp
string s = "Hello";
s.append(" world"); // 追加 C 风格字符串，得到 "Hello world"
s.append(3, '!');    // 追加 3 个感叹号
s.append("abcdef", 1, 3); // 从来源字符串下标 1 开始取 3 个字符，追加 "bcd"
```

拼接之后，原字符串会被修改。对简单拼接，`+=` 也很常见：

```cpp
s += "!";
s += 'A';
```

不要把两个概念混淆：`append("text")` 是把字符串追加到末尾；`insert(pos, "text")` 是在指定位置插入。

## 6. `vector` 能不能像 `string` 一样截取

`vector` 没有内建的 `substr()`，但可用迭代器范围构造一个新的 vector。范围仍是左闭右开 `[first, last)`：

```cpp
vector<int> v{10, 20, 30, 40, 50};
vector<int> part(v.begin() + 1, v.begin() + 4);
// part 为 {20, 30, 40}，包含下标 1、2、3，不包含下标 4
```

这里得到的是**独立副本**；修改 `part` 不会改动 `v`。边界必须合法：`0 <= first <= last <= v.size()`。如果用整数下标计算，注意不要超出 `v.end()`：

```cpp
size_t first = 1;
size_t last = 4;
if (first <= last && last <= v.size()) {
    vector<int> part(v.begin() + first, v.begin() + last);
}
```

若只需要处理子区间，不必复制整个 vector，可把迭代器范围直接传给算法：

```cpp
sort(v.begin() + 1, v.begin() + 4); // 只排序下标 1、2、3
```

`string` 则有成员函数 `substr(pos, count)`，返回一个新的字符串副本：

```cpp
string text = "abcdef";
string part = text.substr(1, 3); // "bcd"：从下标 1 开始取最多 3 个字符
```

`vector` 的范围构造和 `string::substr` 都会复制元素。若要避免复制，可考虑使用迭代器范围，或使用 `std::span`（C++20，适用于连续存储的 vector）和 `std::string_view`（C++17，适用于字符串）。这些视图不拥有数据；原容器销毁或相关存储失效后，视图也不能继续使用。

## 7. 如何通过元素值获得迭代器

先根据容器类型选择查找接口。查找成功时使用返回的迭代器，失败时返回 `end()`；因此使用前先检查。

### `vector`：`std::find`

```cpp
vector<int> v{10, 20, 30, 20};
int target = 20;
auto it = find(v.begin(), v.end(), target);

if (it != v.end()) {
    cout << *it; // 20；找到第一个匹配值
    auto index = distance(v.begin(), it); // 需要位置时转换成下标
}
```

`std::find` 需要 `#include <algorithm>`。它从头到尾线性搜索，返回第一个匹配元素的迭代器；不存在时返回 `v.end()`。`std::distance` 需要 `<iterator>`，可用于计算迭代器间距离。

### `set`：成员函数 `find`

```cpp
set<int> s{10, 20, 30};
auto it = s.find(20);
if (it != s.end()) {
    cout << *it;
}
```

`set` 默认唯一，所以最多只有一个匹配值。`multiset` 允许重复，`find` 返回其中一个匹配元素的迭代器。

### `string`：`find` 先返回下标，再转换

```cpp
string text = "hello";
auto pos = text.find('l'); // string::find 返回下标，不是迭代器

if (pos != string::npos) {
    auto it = text.begin() + pos;
    cout << *it; // 'l'；这是第一次出现的位置
}
```

一定要先判断 `pos != string::npos`，再做 `begin() + pos`。若要查找子串后取得其首字符迭代器，也可对成功返回的位置用同样的转换方式。

**记忆：**`vector` 用 `std::find(begin, end, value)`，`set` 用 `set.find(value)`，`string` 用 `string.find(value)`（返回下标）。所有情况下都先判断是否找到，再解引用或转换位置。
<!--stackedit_data:
eyJoaXN0b3J5IjpbOTQ3NzA5NjkwXX0=
-->