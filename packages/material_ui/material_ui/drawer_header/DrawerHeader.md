---
title: DrawerHeader
slug: DrawerHeader-class
---

Material Design 抽屉最顶部的区域。该头部的 [child] 组件（如果存在）会被放置在一个 [Container] 内，其 [decoration] 可作为参数传入，并按给定的 [padding] 进行内缩。

属于 Material Design [Drawer] 的一部分。

要求其祖先节点中必须有一个 [Material] 组件。将 [DrawerHeader] 放入 [Drawer] 中即可满足此条件。

另请参阅：

- [UserAccountsDrawerHeader]，[DrawerHeader] 的一个变体，专门用于展示用户账户。
- <https://material.io/design/components/navigation-drawer.html>

## 构造函数

### new

```dart
const DrawerHeader({
  super.key,
  Decoration? decoration,
  EdgeInsetsGeometry? margin = const EdgeInsets.only(bottom: 8.0),
  EdgeInsetsGeometry padding = const EdgeInsets.fromLTRB(
    16.0,
    16.0,
    16.0,
    8.0,
  ),
  Duration duration = const Duration(milliseconds: 250),
  Curve curve = Curves.fastOutSlowIn,
  required Widget? child,
})
```

创建一个 Material Design 抽屉头部。

要求其祖先节点中必须有一个 [Material] 组件。

## 实例属性

### child

放置在抽屉头部内的组件，按 [padding] 进行内缩。

该组件会被调整为与头部相同的尺寸。要精确定位子组件，可以考虑使用 [Align] 或 [Center] 组件。

{@macro flutter.widgets.ProxyWidget.child}

### curve

[decoration] 动画所使用的曲线。

### decoration

抽屉头部主 [Container] 的装饰，可用于设置背景。

该装饰会延伸到系统状态栏下方。

如果发生变化，会按照 [duration] 和 [curve] 进行动画过渡。

### duration

[decoration] 动画的持续时间。

### margin

抽屉头部周围的外边距。

### padding

用于内缩 [child] 的内边距。

[DrawerHeader] 会额外按系统状态栏的高度偏移子组件。

如果子组件为 null，则该内边距不起作用。
