# C++ `vector` 的常见应用

本文配合 [01：`vector`、`set`、`string` 基础复习](01-cpp-vector-set-string.md) 阅读。

## 1. 把 `vector` 当作可增长的数组

`vector<T>` 保存一串相同类型的元素，按插入顺序排列，可以重复，并能在运行时增长或缩小：

```cpp
#include <iostream>
#include <vector>
#include <cstddef>

int main() {
    std::vector<int> scores;
    scores.push_back(85);
    scores.push_back(92);
    scores.emplace_back(78);

    for (std::size_t i = 0; i < scores.size(); ++i) {
        std::cout << scores[i] << ' ';
    }
}
```

常见用途：保存数量事先不确定的输入、分数、商品、任务或其他同类型数据。若已知大致数量，可用 `reserve(n)` 预留容量；它不改变元素数量（`size()`）。

## 2. 二维数据：`vector<vector<T>>`

`vector<vector<int>>` 是“元素类型为 `vector<int>` 的 vector”。外层每个元素都是一行内层 vector，因此可以用它表示矩阵、棋盘或表格：

```cpp
std::vector<std::vector<int>> grid{
    {1, 2, 3},
    {4, 5, 6}
};

int value = grid[1][2]; // 第 2 行、第 3 列，值为 6
grid[0][1] = 9;         // 把第 1 行、第 2 列改成 9
```

C++ 下标从 `0` 开始，所以上例的 `grid[1][2]` 是第二行第三列。

### 创建固定行列数的表格

```cpp
std::size_t rows = 3;
std::size_t cols = 4;
std::vector<std::vector<int>> matrix(
    rows,
    std::vector<int>(cols, 0)
);
```

这会创建 3 行、每行 4 列，初值全为 0。访问元素前，行下标必须小于 `matrix.size()`，列下标必须小于对应行的 `matrix[row].size()`。

### 遍历二维 vector

```cpp
for (const auto& row : matrix) {
    for (int value : row) {
        std::cout << value << ' ';
    }
    std::cout << '\n';
}
```

`const auto& row` 避免复制整行；若要修改元素，可去掉 `const`：

```cpp
for (auto& row : matrix) {
    for (int& value : row) {
        value += 1;
    }
}
```

### 每行长度可以不同

嵌套 vector 不要求每行一样长，这种结构有时称为“锯齿数组”：

```cpp
std::vector<std::vector<int>> rows{
    {1, 2},
    {3, 4, 5},
    {6}
};

rows[1].push_back(7); // 只给第二行追加元素
```

因此，不规则数据可以自然表示；但访问列之前，要检查那一行自己的长度。不要在可能为空的二维 vector 上直接写 `matrix[0].size()`，否则空表时会越界。

## 3. 坐标怎样表示

### 少量示例：用内层 vector 表示坐标

如果每个元素都约定为 `{x, y}`，可以用二维 vector 保存多个二维坐标：

```cpp
std::vector<std::vector<int>> points{
    {2, 5},
    {7, 1},
    {-3, 4}
};

int x = points[0][0]; // 第一个点的 x 坐标：2
int y = points[0][1]; // 第一个点的 y 坐标：5
```

这里“外层 vector 是点的列表，内层 vector 是一个点的坐标”。它很直观，但每个点的坐标数量并未由类型保证；某个内层 vector 若只有一个数，访问 `[1]` 就会越界。

### 二维坐标更推荐 `struct` 或 `std::pair`

二维坐标总是两个分量时，用有名字的字段通常更清楚，也能避免把 x、y 搞反：

```cpp
struct Point {
    int x;
    int y;
};

std::vector<Point> points{
    {2, 5},
    {7, 1},
    {-3, 4}
};

std::cout << points[0].x << ", " << points[0].y;
```

也可以使用 `std::pair<int, int>`：

```cpp
#include <utility>

std::vector<std::pair<int, int>> points{
    {2, 5},
    {7, 1}
};

int x = points[0].first;
int y = points[0].second;
```

`vector<int> point{2, 5}` 适合简短示例或坐标维数可变的场景；若业务含义固定为二维坐标，`Point{x, y}` 通常可读性更好。

## 4. 图的邻接表

若图有 `n` 个顶点，每个顶点连向若干其他顶点，可用 `vector<vector<int>>` 表示邻接表：

```cpp
int n = 4;
std::vector<std::vector<int>> graph(n);

graph[0].push_back(1); // 添加 0 -> 1
graph[0].push_back(2); // 添加 0 -> 2
graph[1].push_back(3); // 添加 1 -> 3
```

`graph[u]` 保存从顶点 `u` 出发的邻居。无向图添加一条边时，通常要在两个方向各添加一次：

```cpp
graph[0].push_back(1);
graph[1].push_back(0);
```

邻接表适合边数相对较少的图；每个顶点的邻居数量可以不同，正好适合每行长度可变的嵌套 vector。

## 5. 用 vector 统计或收集结果

### 计数数组

当值的范围较小且已知时，可以让下标代表某个值，vector 元素保存其出现次数：

```cpp
std::vector<int> frequency(10, 0); // 统计 0 到 9
std::vector<int> digits{1, 2, 1, 5, 2, 1};

for (int digit : digits) {
    ++frequency[digit];
}
```

此写法要求每个 `digit` 都在 `[0, frequency.size())` 范围内；值域很大或是负数时，通常改用 `map` / `unordered_map`。

### 收集筛选结果

```cpp
std::vector<int> values{3, 8, 1, 10, 5};
std::vector<int> evenValues;

for (int value : values) {
    if (value % 2 == 0) {
        evenValues.push_back(value);
    }
}
```

`push_back` 将现有元素追加到末尾。若要在末尾直接构造复杂对象，也可用 `emplace_back`。

## 6. 访问安全和常见陷阱

- `v[i]` 不做边界检查；需要检查时使用 `v.at(i)`。对二维 vector，两个维度都要合法。
- `matrix[row][col]` 访问前确保 `row < matrix.size()`，并且 `col < matrix[row].size()`。
- 空 vector 上不能访问 `front()`、`back()` 或 `v[0]`。
- `vector<vector<T>>` 是多个独立的内层 vector，不保证整张表像 C 风格二维数组那样连续存储。
- 外层 vector 扩容可能使指向其行元素的引用或迭代器失效；对某个内层 vector 插入/删除也可能使该行内的迭代器失效。
- 如果所有行列数固定且追求紧凑连续布局，可以考虑一维 vector，用 `data[row * cols + col]` 映射二维坐标；必须确保 `cols` 正确且下标未越界。

## 7. 一维 vector 映射二维坐标

固定 `rows × cols` 的矩阵也可以放进一个一维 vector：

```cpp
std::size_t rows = 3;
std::size_t cols = 4;
std::vector<int> data(rows * cols, 0);

std::size_t row = 1;
std::size_t col = 2;
data[row * cols + col] = 9;
```

按行存储时，二维位置 `(row, col)` 对应的一维下标是 `row * cols + col`。要保证 `row < rows`、`col < cols`，并避免 `rows * cols` 溢出。矩阵规模固定且需要连续内存时这种表示常见；行长度需要变化时，嵌套 vector 更方便。

## 8. 选择哪种表示

| 需求 | 常见表示 |
|---|---|
| 数量动态的一串同类型元素 | `vector<T>` |
| 固定行列的表格或棋盘，写法直观 | `vector<vector<T>>` |
| 二维坐标集合 | `vector<Point>` 或 `vector<pair<int, int>>` |
| 每个顶点邻居数不同的图 | `vector<vector<int>>` 邻接表 |
| 固定尺寸且需要一块连续存储的矩阵 | `vector<T>` 加 `row * cols + col` 下标映射 |
| 需要自动排序、去重的值集合 | `set<T>`，而不是 `vector<T>` |
