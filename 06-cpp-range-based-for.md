# C++ 基于范围的 `for` 循环

基于范围的 `for`（range-based for，也常叫范围 `for` 或 range-for）从 C++11 开始提供。它按顺序遍历一个范围中的每个元素，适用于 `vector`、`string`、数组、`set` 等容器，通常不需要自己管理下标或迭代器。

## 1. 基本语法

```cpp
for (元素变量声明 : 范围) {
    // 使用当前元素
}
```

冒号右边是要遍历的容器或数组；每一轮循环都会把其中一个元素绑定或复制到冒号左边声明的变量中。

```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30};

    for (int value : numbers) {
        std::cout << value << ' ';
    }
}
```

输出 `10 20 30`。遍历顺序与容器的迭代顺序一致：`vector` 按元素顺序；`set` 按排序顺序。

## 2. 值、引用、常量引用：最重要的区别

### 值：得到副本

```cpp
for (int value : numbers) {
    value += 1; // 只修改本轮的局部副本，不会修改 numbers
}
```

这里的 `value` 是每个元素的拷贝。适用于元素较小且只需要读取或对副本进行临时操作的情况，但大型对象复制可能有额外开销。

### 引用：直接访问原元素

```cpp
for (int& value : numbers) {
    value += 1; // 修改 numbers 中对应的元素
}
```

`int&` 是引用，不复制元素。要修改容器中的元素时用可修改引用；前提是容器元素允许修改。`set` 的键是有序键，不允许通过迭代器修改，因此不能用 range-for 引用来改它的元素。

### 常量引用：不复制，也不能修改

```cpp
for (const int& value : numbers) {
    std::cout << value << ' '; // 只读，不复制
}
```

遍历较大的对象或只读遍历时，常用 `const auto&`：

```cpp
for (const auto& item : items) {
    // 只读使用 item
}
```

简单的 `int` 等小类型按值遍历通常也很合适。记住：`auto` 会推导元素类型；`auto&` 引用原元素；`const auto&` 只读引用原元素。

| 写法 | 是否复制元素 | 能否通过变量修改原元素 | 常见用途 |
|---|---:|---:|---|
| `auto item` | 是 | 否 | 小对象，或需要独立副本 |
| `auto& item` | 否 | 能（若元素允许修改） | 修改原容器元素 |
| `const auto& item` | 否 | 不能 | 高效只读遍历 |

## 3. 遍历不同容器

### 遍历 `vector`

```cpp
std::vector<int> values{3, 1, 4};
for (int value : values) {
    std::cout << value << ' ';
}
```

### 遍历 `string`

```cpp
std::string text = "cat";
for (char ch : text) {
    std::cout << ch << '\n';
}
```

`std::string` 的每个元素是一个 `char`，不是一个完整的 UTF-8 可见字符；非 ASCII 文本可能由多个 `char` 编码单元组成。

### 遍历 `set`

```cpp
std::set<int> values{4, 1, 3};
for (int value : values) {
    std::cout << value << ' '; // 输出 1 3 4
}
```

`set` 会按比较规则排列元素；range-for 遵循这个顺序。不能在循环中修改 `set` 元素的值。

### 遍历二维 `vector`

```cpp
std::vector<std::vector<int>> grid{
    {1, 2, 3},
    {4, 5, 6}
};

for (const auto& row : grid) {
    for (int value : row) {
        std::cout << value << ' ';
    }
    std::cout << '\n';
}
```

外层循环每次取得一行，内层循环再读取该行的元素。使用 `const auto& row` 可避免复制整行。

## 4. 需要下标时怎么办

range-for 直接给出元素，不会自动提供当前下标。如果逻辑需要元素位置，例如同时访问两个 vector 的同一位置，用传统下标循环：

```cpp
for (std::size_t i = 0; i < values.size(); ++i) {
    std::cout << i << ": " << values[i] << '\n';
}
```

如果只想记录遍历次数，也可以自己维护计数器：

```cpp
std::size_t index = 0;
for (const auto& value : values) {
    std::cout << index << ": " << value << '\n';
    ++index;
}
```

但若要通过下标访问或修改同位置的其他序列，使用下标循环往往更清楚，也可避免两个范围长度不一致的问题。

## 5. `break`、`continue` 和只读遍历

range-for 循环体内可以使用普通循环控制语句：

```cpp
for (int value : values) {
    if (value < 0) {
        continue; // 跳过本轮，继续下一个元素
    }
    if (value == 10) {
        break; // 结束整个循环
    }
    std::cout << value << ' ';
}
```

只读时优先考虑 `const auto&`，这样表达出“不修改元素”的意图：

```cpp
for (const auto& value : values) {
    std::cout << value << ' ';
}
```

## 6. 结构化绑定：同时解包多个值（C++17）

对于 map，range-for 的每个元素是键值对。C++17 起可用结构化绑定分别取得键和值：

```cpp
#include <map>

std::map<std::string, int> ages{
    {"Lin", 20},
    {"Mei", 22}
};

for (const auto& [name, age] : ages) {
    std::cout << name << ": " << age << '\n';
}
```

这里 `name` 是键，`age` 是值。对 map 的普通遍历中，键不能被修改；需要修改映射值时可通过可修改绑定访问 `age`：

```cpp
for (auto& [name, age] : ages) {
    ++age; // 修改 map 中保存的值
}
```

此语法需要 C++17；C++11/14 可以显式访问 `item.first` 和 `item.second`。

## 7. range-for 能不能边遍历边增删元素？

通常不要在 range-for 遍历容器时对它增删元素。range-for 内部持有迭代器；`vector` 添加元素可能重新分配内存，擦除元素会使相关迭代器失效。继续遍历可能导致未定义行为或漏掉元素。

例如，不要这样写：

```cpp
for (int value : values) {
    if (value == 2) {
        values.push_back(9); // 可能使循环内部迭代器失效
    }
}
```

如要删除 `vector` 中满足条件的值，C++11 到 C++17 可用 erase-remove 惯用法：

```cpp
#include <algorithm>

values.erase(
    std::remove_if(values.begin(), values.end(),
                   [](int value) { return value % 2 == 0; }),
    values.end()
);
```

C++20 起可使用：

```cpp
#include <vector>

std::erase_if(values, [](int value) { return value % 2 == 0; });
```

如果需要在遍历时按条件删除，也可使用迭代器循环，并在 `erase` 后接住它返回的下一个有效迭代器。参见 [03：迭代器、访问、插入与擦除](03-cpp-iterators-insert-erase.md)。

若需要在遍历期间添加新元素，先在独立容器中收集待添加内容，结束遍历后再插入，通常更安全。

## 8. 它大致等价于什么

对有 `begin()` 和 `end()` 的范围，range-for 大致可理解为下面的迭代器循环：

```cpp
for (auto it = values.begin(); it != values.end(); ++it) {
    const auto& value = *it;
    // 循环体
}
```

这只是帮助理解的近似写法；语言规则还会处理数组等情形。重点是 range-for 帮你管理迭代器递增和结束判断，但不会免除容器修改导致的迭代器失效规则。

## 9. 快速选择

- 只读且元素可能较大：`for (const auto& item : container)`。
- 要修改容器中每个元素：`for (auto& item : container)`（`set` 元素除外）。
- 元素很小，或需要副本：`for (auto item : container)`。
- 需要元素下标：用下标循环，或显式维护计数器。
- 遍历中要删除元素：不要直接用 range-for 擦除；用迭代器循环或 erase-remove / `std::erase_if`。
