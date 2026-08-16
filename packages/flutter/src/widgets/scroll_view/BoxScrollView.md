---
title: BoxScrollView
slug: BoxScrollView-class
---

使用单一子组件布局模型的 [ScrollView]。

{@template flutter.widgets.BoxScroll.scrollBehaviour}
[ScrollView] 通常会装饰有 [Scrollbar] 和越界滚动指示器，这些都由继承而来的 [ScrollBehavior] 管理。在 ScrollView 上方放置 [ScrollConfiguration] 可以修改该 ScrollView 的这些行为，也可以通过向 [MaterialApp.scrollBehavior] 或 [CupertinoApp.scrollBehavior] 提供 ScrollBehavior 来实现应用范围内的统一管理。
{@endtemplate}

另请参阅：

- [ListView]，一种使用线性布局模型的 [BoxScrollView]。
- [GridView]，一种使用二维布局模型的 [BoxScrollView]。
- [CustomScrollView]，可以将多种子组件布局模型组合到单个滚动视图中。

## 构造函数

### new

```dart
const BoxScrollView({
  Key? key,
  Axis scrollDirection,
  bool reverse,
  ScrollController? controller,
  bool? primary,
  ScrollPhysics? physics,
  bool shrinkWrap,
  EdgeInsetsGeometry? padding,
  double? cacheExtent,
  ScrollCacheExtent? scrollCacheExtent,
  int? semanticChildCount,
  DragStartBehavior dragStartBehavior,
  ScrollViewKeyboardDismissBehavior? keyboardDismissBehavior,
  String? restorationId,
  Clip clipBehavior,
  HitTestBehavior hitTestBehavior,
})
```

创建使用单一子组件布局模型的 [ScrollView]。

如果 [primary] 参数为 true，则 [controller] 必须为 null。

## 实例属性

### padding

子组件内缩的空间大小。

## 实例方法

### buildChildLayout

```dart
Widget buildChildLayout(BuildContext context)
```

子类应重写此方法以构建布局模型。
