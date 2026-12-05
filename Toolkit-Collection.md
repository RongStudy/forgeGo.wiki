# Toolkit Collection

稳定、可选，适合无副作用的切片转换，不引入第三方运行时依赖。安装 `go get github.com/RongStudy/forgeGo/toolkit/collection@v1.0.0`。

```go
package main

import (
	"fmt"
	"strconv"

	"github.com/RongStudy/forgeGo/toolkit/collection"
)

func main() {
	src := []int{2, 3, 2, 4}
	fmt.Println(collection.Map(src, strconv.Itoa))
	nums, err := collection.MapErr([]string{"42", "invalid"}, strconv.Atoi)
	fmt.Println(nums, err)
	fmt.Println(collection.Filter(src, func(n int) bool { return n%2 == 0 }))
	fmt.Println(collection.FilterMap(src, func(n int) (int, bool) { return n - 2, n%2 == 0 }))
	fmt.Println(collection.GroupBy(src, func(n int) int { return n % 2 }))
	fmt.Println(collection.ToMap(src, func(n int) (int, int) { return n % 2, n }))
	fmt.Println(collection.Unique(src))
	fmt.Println(collection.UniqueBy(src, func(n int) int { return n % 2 }))
}
```

| API | 语义与边界 |
|---|---|
| `Map` | 按输入顺序转换，输出 `[]R` |
| `MapErr` | 首错返回 nil 和带零基下标的错误，保留错误链 |
| `Filter` | 顺序保留符合条件的元素，返回输入切片类型 `S` |
| `FilterMap` | 回调返回值和是否保留；零值可以保留 |
| `GroupBy` | 返回 `map[K]S`，组内保序且不去重，map 键无遍历顺序 |
| `ToMap` | 相等的键以后项覆盖前项（即使后项值为零） |
| `Unique` | 元素需可比较，稳定保留首次出现值 |
| `UniqueBy` | 只要求所选键可比较，元素可以不可比较 |

切片输入约束为 `S ~[]E`。切片输出区分 nil 与非 nil 空；map 输出始终可写。非空结果拥有独立的底层切片，元素保持浅拷贝。回调同步执行，不能为 nil 或并发改写输入；panic 由调用方处理。map 操作仍遵循 Go 键规则。组件不持有资源；排序、查找等用标准库 `slices` / `maps`。

[Toolkit 概览](Project-Overview) · [示例与测试](https://github.com/RongStudy/forgeGo/tree/v1.0.0/toolkit/collection)
