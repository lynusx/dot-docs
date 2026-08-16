---
title: PreferredSize
slug: PreferredSize-class
---

一个具有首选尺寸的组件。

此组件不会对其子组件施加任何约束，也不会以任何方式影响子组件的布局。它只是对外声明一个可供父组件使用的首选尺寸。

像 [Scaffold] 这样的父组件使用 [PreferredSizeWidget] 来要求其子组件实现该接口。若要为任意组件赋予一个首选尺寸，以便将其用在类型为该接口的 `child` 属性中，可以使用此组件 [PreferredSize]。

像 [AppBar] 这样的组件本身就实现了 [PreferredSizeWidget]，因此对它们来说没有必要使用此 [PreferredSize] 组件。

{@tool dartpad}
此示例展示了一个类似 [AppBar] 的自定义组件，它使用了一个高度设置为 80 逻辑像素的 [PreferredSize] 组件。更改该 [PreferredSize] 即可改变这个自定义 app bar 的高度。

** See code in examples/api/lib/widgets/preferred_size/preferred_size.0.dart **
{@end-tool}

另请参阅：

- [AppBar.bottom] 和 [Scaffold.appBar]，它们都要求传入具有首选尺寸的组件。
- [PreferredSizeWidget]，此组件所实现的、用于对外暴露首选尺寸的接口。
- [AppBar] 和 [TabBar]，它们都实现了 PreferredSizeWidget。

## 构造函数

### new

```dart
const PreferredSize({
  Key? key,
  required Size preferredSize,
  required Widget child,
})
```

创建一个具有首选尺寸、可供父组件查询的组件。

## 实例属性

### child

此组件在组件树中下方的子组件。

{@macro flutter.widgets.ProxyWidget.child}
