---
title: FlexibleSpaceBarSettings
slug: FlexibleSpaceBarSettings-class
---

向 [FlexibleSpaceBar] 提供尺寸和不透明度信息。

另请参阅：

- [FlexibleSpaceBar]，创建一个灵活空间栏。

## 构造函数

### new

```dart
const FlexibleSpaceBarSettings({
  super.key,
  required double toolbarOpacity,
  required double minExtent,
  required double maxExtent,
  required double currentExtent,
  required super.child,
  bool? isScrolledUnder,
  bool? hasLeading,
})
```

创建一个 Flexible Space Bar Settings 组件。

由 [Scaffold] 和 [SliverAppBar] 使用。[child] 的组件树中必须包含一个 [FlexibleSpaceBar] 组件，这些设置才会生效。

## 实例属性

### currentExtent

如果 [FlexibleSpaceBar.title] 或 [FlexibleSpaceBar.background] 非空，此值会在初始化时用于计算这些元素的相对缩放比例。

### hasLeading

如果 FlexibleSpaceBar 有一个前导组件，则为 true。

[FlexibleSpaceBar] 使用此值来确定前导组件和标题之间是否应留有间隙。

如果调用方尚未确定 FlexibleSpaceBar 是否有前导组件，则为 null。

### isScrolledUnder

如果 FlexibleSpaceBar 与主可滚动区域的内容重叠，则为 true。

[AppBar] 使用此值，根据 [WidgetState.scrolledUnder] 解析 [AppBar.backgroundColor]，即让应用在内容向上滚动到应用栏后方时能够指定不同的颜色。

如果调用方尚未确定 FlexibleSpaceBar 是否与主可滚动区域的内容重叠，则为 null。

### maxExtent

结果 [FlexibleSpaceBar] 完全展开时的最大高度。

### minExtent

结果 [FlexibleSpaceBar] 完全折叠时的最小高度。

### toolbarOpacity

影响工具栏内文本的透明程度。
