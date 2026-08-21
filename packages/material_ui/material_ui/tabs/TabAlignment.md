---
title: TabAlignment
slug: TabAlignment-enum
---

定义选项卡在 [TabBar] 中的水平对齐方式。

另请参阅：

- [TabBar]，用于显示一行选项卡。
- [TabBarView]，用于显示当前选中选项卡对应的组件。
- [TabBar.tabAlignment]，用于定义选项卡在 [TabBar] 内的水平对齐方式。

## 枚举值

### start

如果 [TabBar.isScrollable] 为 true，选项卡会对齐到 [TabBar] 的起始位置，否则会抛出异常。

不建议在 [ThemeData.useMaterial3] 为 false 时设置 [TabAlignment.start]。

### startOffset

如果 [TabBar.isScrollable] 为 true，选项卡会以 52.0 像素的偏移量对齐到 [TabBar] 的起始位置，否则会抛出异常。

不建议在 [ThemeData.useMaterial3] 为 false 时设置 [TabAlignment.startOffset]。

### fill

如果 [TabBar.isScrollable] 为 false，选项卡会被拉伸以填满 [TabBar]，否则会抛出异常。

### center

选项卡对齐到 [TabBar] 的中心位置。
