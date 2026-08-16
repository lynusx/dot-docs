---
title: RawScrollbar
slug: RawScrollbar-class
---

一个可扩展的基类，用于构建带淡入淡出效果的滚动条。

要为 [ScrollView]（如 [ListView] 或 [CustomScrollView]）添加滚动条，可以用 [RawScrollbar] 组件包裹该滚动视图组件。

{@youtube 560 315 https://www.youtube.com/watch?v=DbkIQSvwnZc}

{@template flutter.widgets.Scrollbar}
滚动条滑块表示 [ScrollView] 中当前实际可见的部分。

默认情况下，滑块会随子级滚动视图的滚动而淡入淡出。当 [thumbVisibility] 为 true 时，滚动条滑块将始终保持可见，不再应用淡入淡出动画。这要求给 [controller] 提供与该可滚动组件关联的 [ScrollController]，或者该可滚动组件正在使用 [PrimaryScrollController]。

如果滚动条包裹了多个 [ScrollView]，它默认只响应最近的那个 ScrollView，并显示对应的滚动条滑块。可以通过 [notificationPredicate] 自定义 Scrollbar 应该监听哪些 [ScrollNotification]。

如果子级 [ScrollView] 的长度是无限的，[RawScrollbar] 将不会被绘制。这种情况下，滚动条无法准确表示可见区域的相对位置，也无法在拖动滑块或点击轨道时计算出准确的偏移量。

### 交互

滚动条是可交互的，若未设置 [controller]，则可以使用 [PrimaryScrollController]。可交互的滚动条滑块可以沿 [ScrollView] 的主轴方向拖动，以改变 [ScrollPosition]。点击滑块之外的轨道区域会根据相对于滑块的位置触发 [ScrollIncrementType.page]。

使用 [PrimaryScrollController] 时，它不能同时关联多个 [ScrollPosition]。未提供 [ScrollController] 且 [ScrollView.scrollDirection] 为 [Axis.vertical] 的 [ScrollView] 会自动将其 ScrollPosition 关联到 PrimaryScrollController。这种情况下，请为每个 [Scrollable] 提供唯一的 ScrollController，以避免多个 ScrollPosition 关联到同一个 PrimaryScrollController。

{@tool dartpad}
本示例展示了一个在同一路由中包含两个可滚动组件的应用。由于每个路由默认只有一个 [PrimaryScrollController]，且这两个可滚动组件的滚动方向都是 [Axis.vertical]，它们在移动平台上都会尝试关联到该控制器。[Scrollbar] 不支持多个位置关联到同一个控制器，因此为其中一个 [ListView] 及其 [Scrollbar] 提供了唯一的 [ScrollController]。桌面平台不会自动关联到 PrimaryScrollController，需要将 [ScrollView.primary] 设为 true 才能使用 PrimaryScrollController。

另外，也可以在其中一个 [ListView] 之上新建一个 PrimaryScrollController。

** See code in examples/api/lib/widgets/scrollbar/raw_scrollbar.0.dart **
{@end-tool}

### 桌面平台上的自动滚动条

在 [TargetPlatformVariant.desktop] 平台上，大多数 [Scrollable] 组件默认都会添加滚动条。这是通过应用 [ScrollConfiguration] 中的 [ScrollBehavior.buildScrollbar] 实现的。未使用 [PrimaryScrollController] 或未提供 [ScrollController] 的可滚动组件，会获得一个专用于该 Scrollbar 的 ScrollController。这种情况下，除非 [interactive] 为 false，否则只能有一个可滚动组件使用 PrimaryScrollController。要阻止 [Axis.vertical] 的可滚动组件使用 PrimaryScrollController，可将 [ScrollView.primary] 设为 false。以下可滚动组件不会自动应用滚动条：

- [EditableText]
- [ListWheelScrollView]
- [PageView]
- [NestedScrollView]
- [DropdownButton]

可以通过设置 `scrollbars` 为 false 的 [ScrollBehavior] 来为整个应用禁用默认滚动条。

{@tool snippet}

```dart
MaterialApp(
  scrollBehavior: const MaterialScrollBehavior()
    .copyWith(scrollbars: false),
  home: Scaffold(
    appBar: AppBar(title: const Text('Home')),
  ),
)
```

{@end-tool}

{@tool dartpad}
本示例展示了如何为一个 [Scrollable] 组件禁用默认滚动条，以避免在桌面平台运行时出现重复的滚动条。

** See code in examples/api/lib/widgets/scrollbar/raw_scrollbar.desktop.0.dart **
{@end-tool}
{@endtemplate}

{@tool dartpad}
本示例展示了一个在滚动过程中执行淡入淡出动画的 [RawScrollbar]。RawScrollbar 会在用户滚动时淡入，在滚动停止时淡出。由于 [GridView] 的滚动方向为 [Axis.vertical] 且未提供 [ScrollController]，它使用了 [PrimaryScrollController]。

** See code in examples/api/lib/widgets/scrollbar/raw_scrollbar.1.dart **
{@end-tool}

{@tool dartpad}
当 `thumbVisibility` 为 true 时，滚动条滑块将始终保持可见，不再应用淡入淡出动画。这要求为 [RawScrollbar] 和 [GridView] 的 `controller` 都提供 [ScrollController]。另外，只要 [PrimaryScrollController] 关联到与 GridView 对应的唯一 [ScrollPosition]，也可以自动使用它。

** See code in examples/api/lib/widgets/scrollbar/raw_scrollbar.2.dart **
{@end-tool}

另请参阅：

- [ListView]，用于显示线性、可滚动的子组件列表。
- [GridView]，用于显示二维、可滚动的子组件数组。

## 构造函数

### new

```dart
const RawScrollbar({
  Key? key,
  required Widget child,
  ScrollController? controller,
  bool? thumbVisibility,
  OutlinedBorder? shape,
  Radius? radius,
  double? thickness,
  Color? thumbColor,
  double minThumbLength = _kMinThumbExtent,
  double? minOverscrollLength,
  bool? trackVisibility,
  Radius? trackRadius,
  Color? trackColor,
  Color? trackBorderColor,
  Duration fadeDuration = _kScrollbarFadeDuration,
  Duration timeToFade = _kScrollbarTimeToFade,
  Duration pressDuration = Duration.zero,
  ScrollNotificationPredicate notificationPredicate =
      defaultScrollNotificationPredicate,
  bool? interactive,
  ScrollbarOrientation? scrollbarOrientation,
  double mainAxisMargin = 0.0,
  double crossAxisMargin = 0.0,
  EdgeInsetsGeometry? padding,
})
```

创建一个包裹给定 [child] 的基本原始滚动条。

[child]，或 [child] 的某个后代组件，应当是 [ScrollNotification] 通知的来源，通常是一个 [Scrollable] 组件。

## 实例属性

### child

{@template flutter.widgets.Scrollbar.child}
该组件树中位于本组件下方的子组件。

滚动条将叠加显示在该子组件之上。该子组件（及其子树）应包含 [ScrollNotification] 通知的来源。在桌面平台上，[Scrollbar] 通常由 [ScrollBehavior.buildScrollbar] 方法创建，此时 child 通常就是传给该方法的参数。

通常是 [ListView] 或 [CustomScrollView]。
{@endtemplate}

### controller

{@template flutter.widgets.Scrollbar.controller}
用于实现滚动条拖动功能的 [ScrollController]。

如果没有向 controller 传值，默认行为是使用 [PrimaryScrollController.of] 自动在最近的 ScrollController 上启用滚动条拖动。

如果传入了 ScrollController，则在滚动条滑块上拖动会更新与该控制器关联的 [ScrollPosition]。该组件的某个有状态祖先组件需要管理这个 ScrollController，并将其传递给可滚动的后代组件，或者使用 PrimaryScrollController 来共享它。

{@tool snippet}
下面是一个使用 [controller] 属性为多个独立的 ListView 启用滚动条拖动的示例：

```dart
// (e.g. in a stateful widget)

final ScrollController controllerOne = ScrollController();
final ScrollController controllerTwo = ScrollController();

@override
Widget build(BuildContext context) {
  return Column(
    children: <Widget>[
      SizedBox(
       height: 200,
       child: CupertinoScrollbar(
         controller: controllerOne,
         child: ListView.builder(
           controller: controllerOne,
           itemCount: 120,
           itemBuilder: (BuildContext context, int index) => Text('item $index'),
         ),
       ),
     ),
     SizedBox(
       height: 200,
       child: CupertinoScrollbar(
         controller: controllerTwo,
         child: ListView.builder(
           controller: controllerTwo,
           itemCount: 120,
           itemBuilder: (BuildContext context, int index) => Text('list 2 item $index'),
         ),
       ),
     ),
   ],
  );
}
```

{@end-tool}
{@endtemplate}

### crossAxisMargin

从滚动条滑块的侧边到最近的交叉轴边缘的距离，单位为逻辑像素。

滚动条轨道会占用这部分空间。

默认为零。

### fadeDuration

淡入淡出动画的 [Duration]。

默认为 300 毫秒的 [Duration]。

### interactive

{@template flutter.widgets.Scrollbar.interactive}
Scrollbar 是否应可交互，响应滑块上的拖动或轨道区域的点击。

不适用于 [CupertinoScrollbar]，后者始终是可交互的，以匹配原生行为。在 Android 上，滚动条默认不可交互。

当为 false 时，滚动条将不响应手势或悬停事件，并允许点击穿透。

为 null 时默认值为 true，但在 Android 上为 null 时默认值为 false。

另请参阅：

- [RawScrollbarState.enableGestures]，一个可重写的 getter，使用该值来覆盖默认行为。
  {@endtemplate}

### mainAxisMargin

从滚动条滑块的起点或终点到视口最近边缘的距离，单位为逻辑像素。它会影响可用绘制区域的大小。

滚动条轨道会占用这部分空间。

不能为 null，默认值为 0。

### minOverscrollLength

在视口发生过度滚动时，滚动条滑块可以收缩到的最小首选尺寸。

在过度滚动时，为了适配可用的绘制区域，滚动条滑块的尺寸可能会缩小到比 [minOverscrollLength] 更小（例如当 [minOverscrollLength] 大于 [ScrollMetrics.viewportDimension] 与 [mainAxisMargin] 之和时）。

可以通过将 `child` 组件的 `physics` 属性设为 `BouncingScrollPhysics`（一种允许过度滚动的特殊 `ScrollPhysics`）来启用过度滚动。

该值应小于等于 [minThumbLength] 且大于等于 0。为 null 时，默认取 [minThumbLength] 的值。

### minThumbLength

当可滚动总范围很大、当前可见视口很小，且视口未发生过度滚动时，滚动条滑块可以收缩到的最小首选尺寸。

为了适配可用的绘制区域，滚动条滑块的尺寸可能会缩小到比 [minThumbLength] 更小（例如当 [minThumbLength] 大于 [ScrollMetrics.viewportDimension] 与 [mainAxisMargin] 之和时）。

不能为 null，且该值必须大于等于 [minOverscrollLength]（后者又必须 >= 0）。默认值为 18.0。

### notificationPredicate

{@template flutter.widgets.Scrollbar.notificationPredicate}
用于判断某个 [ScrollNotification] 是否应由本组件处理的检查函数。

默认检查 `notification.depth == 0`。也就是说，如果滚动条包裹了多个 [ScrollView]，它只会响应最近的那个 scrollView，并显示对应的滚动条滑块。
{@endtemplate}

### padding

滚动条滑块和轨道应内缩的边距。

为 null 时，使用继承的 [MediaQueryData.padding]。

默认为 null。

### pressDuration

长按触发滚动条滑块拖动手势所需的时长 [Duration]。

默认为 [Duration.zero]。

### radius

滚动条滑块圆角矩形的圆角 [Radius]。

若 [radius] 为 null（默认行为），滚动条将呈矩形。

### scrollbarOrientation

{@macro flutter.widgets.Scrollbar.scrollbarOrientation}

### shape

滚动条滑块的 [OutlinedBorder]。

[radius] 和 [shape] 只能指定其中一个。如果只是想要圆角矩形，直接指定 [radius] 最简单。默认情况下，滚动条滑块的形状是一个简单的矩形。

如果指定了 [shape]，滑块将采用传入的 [OutlinedBorder] 的形状，并用 [thumbColor]（未指定时为灰色）填充。

{@tool dartpad}
本示例展示了如何使用 [StadiumBorder] 来绘制 [RawScrollbar] 中滑块的 [shape]。

** See code in examples/api/lib/widgets/scrollbar/raw_scrollbar.shape.0.dart **
{@end-tool}

### thickness

滚动条在可滚动组件交叉轴方向上的厚度。

若为 null，默认值为 6.0 像素。

### thumbColor

滚动条滑块的颜色。

若为 null，默认值为 Color(0x66BCBCBC)。

### thumbVisibility

{@template flutter.widgets.Scrollbar.thumbVisibility}
表示滚动条滑块应始终可见，即使当前没有正在进行的滚动。

当为 false 时，滚动条将在滚动期间显示，其他情况下淡出。

当为 true 时，滚动条将始终可见，永不淡出。这要求 Scrollbar 能够访问关联的可滚动组件的 [ScrollController]，可以是提供的 [controller]，也可以是当前上下文的 [PrimaryScrollController]。

- 提供 controller 时，必须将同一个 ScrollController 也提供给关联的可滚动组件。
- 对于未提供 [ScrollController] 且 [ScrollView.scrollDirection] 为 [Axis.vertical] 的 [ScrollView]，默认会使用 [PrimaryScrollController]。这一自动行为不适用于 [Axis.horizontal] 的情况。要显式使用 PrimaryScrollController，请将 [ScrollView.primary] 设为 true。

为 null 时默认值为 false。

{@tool snippet}

```dart
// (e.g. in a stateful widget)

final ScrollController controllerOne = ScrollController();
final ScrollController controllerTwo = ScrollController();

@override
Widget build(BuildContext context) {
return Column(
  children: <Widget>[
    SizedBox(
       height: 200,
       child: Scrollbar(
         thumbVisibility: true,
         controller: controllerOne,
         child: ListView.builder(
           controller: controllerOne,
           itemCount: 120,
           itemBuilder: (BuildContext context, int index) {
             return Text('item $index');
           },
         ),
       ),
     ),
     SizedBox(
       height: 200,
       child: CupertinoScrollbar(
         thumbVisibility: true,
         controller: controllerTwo,
         child: SingleChildScrollView(
           controller: controllerTwo,
           child: const SizedBox(
             height: 2000,
             width: 500,
             child: Placeholder(),
           ),
         ),
       ),
     ),
   ],
  );
}
```

{@end-tool}

另请参阅：

- [RawScrollbarState.showScrollbar]，一个可重写的 getter，使用该值来覆盖默认行为。
- [ScrollView.primary]，表示该 ScrollView 是否是与父级 [PrimaryScrollController] 关联的主滚动视图。
- [PrimaryScrollController]，将一个 [ScrollController] 与某个子树关联起来。
  {@endtemplate}

[Scrollbar] 的子类可以使用 [ScrollbarThemeData.thumbVisibility]，根据 [WidgetState] 来隐藏和显示滚动条滑块。

### timeToFade

淡出动画开始前的等待时长 [Duration]。

默认为 600 毫秒的 [Duration]。

### trackBorderColor

滚动条轨道边框的颜色。

只有当 [trackVisibility] 和 [thumbVisibility] 都为 true 时，滚动条轨道才会可见。

若为 null，默认值为 Color(0x1a000000)。

### trackColor

滚动条轨道的颜色。

只有当 [trackVisibility] 和 [thumbVisibility] 都为 true 时，滚动条轨道才会可见。

若为 null，默认值为 Color(0x08000000)。

### trackRadius

滚动条轨道圆角矩形的圆角 [Radius]。

若 [trackRadius] 为 null（默认行为），滚动条的轨道将呈矩形。

### trackVisibility

{@template flutter.widgets.Scrollbar.trackVisibility}
表示滚动条轨道应当可见。

当为 true 时，只要滑块可见，滚动条轨道就会始终可见。如果滚动条滑块不可见，轨道也不会可见。

为 null 时默认值为 false。
{@endtemplate}

[Scrollbar] 的子类可以使用 [ScrollbarThemeData.trackVisibility]，根据 [WidgetState] 来隐藏和显示滚动条滑块。
