---
title: Scaffold
slug: Scaffold-class
---

实现基本的 Material Design 视觉布局结构。

此类提供了用于显示抽屉（drawer）和底部工作表（bottom sheet）的 API。

若要显示持久性底部工作表，请通过 [Scaffold.of] 获取当前 [BuildContext] 对应的 [ScaffoldState]，并使用 [ScaffoldState.showBottomSheet] 函数。

<callout-box>

此示例展示了一个带有 [body] 和 [FloatingActionButton] 的 [Scaffold]。[body] 是放置在 [Center] 中的 [Text]，用于让文本在 [Scaffold] 中居中。[FloatingActionButton] 连接了一个用于递增计数器的回调。

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold.0.dart#body}

</callout-box>

<callout-box>

此示例展示了一个带有蓝灰色 [backgroundColor]、[body] 和 [FloatingActionButton] 的 [Scaffold]。[body] 是放置在 [Center] 中的 [Text]，用于让文本在 [Scaffold] 中居中。[FloatingActionButton] 连接了一个用于递增计数器的回调。

![](https://flutter.github.io/assets-for-api-docs/assets/material/scaffold_background_color.png)

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold.1.dart#body}

</callout-box>

<callout-box>

此示例展示了一个带有 [AppBar]、[BottomAppBar] 和 [FloatingActionButton] 的 [Scaffold]。[body] 是放置在 [Center] 中的 [Text]，用于让文本在 [Scaffold] 中居中。[FloatingActionButton] 使用 [FloatingActionButtonLocation.centerDocked] 居中停靠在 [BottomAppBar] 内。[FloatingActionButton] 连接了一个用于递增计数器的回调。

![](https://flutter.github.io/assets-for-api-docs/assets/material/scaffold_bottom_app_bar.png)

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold.2.dart#body}

</callout-box>

## Scaffold 布局、键盘与"刘海屏"

脚手架（scaffold）会扩展以填满可用空间，通常意味着它会占据整个窗口或设备屏幕。当设备键盘出现时，Scaffold 祖先 [MediaQuery] 组件的 [MediaQueryData.viewInsets] 会发生变化，Scaffold 会因此重建。默认情况下，Scaffold 的 [body] 会调整尺寸以为键盘腾出空间。若要阻止这种调整，请将 [resizeToAvoidBottomInset] 设置为 false。无论哪种情况，若获得焦点的组件位于可滚动容器内，都会被滚动到可见区域。

[MediaQueryData.padding] 值定义了可能不完全可见的区域，例如 iPhone X 上的"刘海"显示区域。Scaffold 的 [body] 不会因此内边距值而内缩，不过 [appBar] 或 [bottomNavigationBar] 通常会使 body 避开该内边距。可以在 Scaffold 的 body 内使用 [SafeArea] 组件来避开刘海屏之类的区域。

## 带可拖动可滚动底部工作表的悬浮操作按钮

如果 [Scaffold.bottomSheet] 是一个 [DraggableScrollableSheet]，且设置了 [Scaffold.floatingActionButton]，当底部工作表被拖动到覆盖超过 Scaffold 70% 的高度时，会并行发生两件事：

- Scaffold 开始显示遮罩层（参见 [ScaffoldState.showBodyScrim]）；以及
- [Scaffold.floatingActionButton] 会通过带有 [Curves.easeIn] 的动画缩小，并在底部工作表覆盖整个 Scaffold 时消失。

一旦底部工作表被向下拖动到覆盖 [Scaffold] 不足 70% 时，遮罩层就会消失，[Scaffold.floatingActionButton] 会动画恢复到正常大小。

## 疑难解答

### 嵌套 Scaffold

Scaffold 设计为 [MaterialApp] 的顶层容器。这意味着，为 Material 应用的每个路由添加一个 Scaffold，即可为应用提供 Material 的基本视觉布局结构。

通常不需要嵌套 Scaffold。例如，在标签页界面中，如果 [bottomNavigationBar] 是 [TabBar]，body 是 [TabBarView]，你可能会想让每个标签页视图都是一个带有不同标题 AppBar 的 Scaffold。但更好的做法是为 [TabController] 添加一个监听器来更新 AppBar。

<callout-box>

为应用的标签页控制器添加一个监听器，以便每次选中新标签页时，应用中唯一那个 Scaffold 的 [AppBar] 标题都会被重置。

```dart
TabController(vsync: tickerProvider, length: tabCount)..addListener(() {
  if (!tabController.indexIsChanging) {
    setState(() {
      // 用新的 AppBar 标题重建外层的 scaffold
      appBarTitle = 'Tab ${tabController.index}';
    });
  }
})
```

</callout-box>

尽管在某些用例中（比如展示嵌入式 Flutter 内容的演示应用）嵌套 Scaffold 是合适的，但最好还是避免嵌套 Scaffold。

另请参阅：

- [AppBar]，通常通过 [appBar] 属性显示在应用顶部的水平栏。
- [BottomAppBar]，通常通过 [bottomNavigationBar] 属性显示在应用底部的水平栏。
- [FloatingActionButton]，通常通过 [floatingActionButton] 属性显示在应用右下角的圆形按钮。
- [Drawer]，通常通过 [drawer] 属性显示在 body 左侧（在手机上通常隐藏）的垂直面板。
- [BottomNavigationBar]，通常通过 [bottomNavigationBar] 属性沿应用底部显示的一排水平按钮。
- [BottomSheet]，通常显示在应用底部附近的浮层。底部工作表既可以是持久性的（此时通过 [ScaffoldState.showBottomSheet] 方法显示），也可以是模态的（此时通过 [showModalBottomSheet] 函数显示）。
- [SnackBar]，一种轻量级消息，可带有可选操作，短暂显示在屏幕底部。使用 [ScaffoldMessengerState.showSnackBar] 方法显示 snack bar。
- [MaterialBanner]，在屏幕顶部、应用栏下方显示一条重要且简洁的消息。使用 [ScaffoldMessengerState.showMaterialBanner] 方法显示 Material 横幅。
- [ScaffoldState]，与此组件关联的 state。
- <https://material.io/design/layout/responsive-layout-grid.html>
- Cookbook：[为屏幕添加抽屉](https://docs.flutter.dev/cookbook/design/drawer)

## 构造函数

### new

```dart
const Scaffold({
  super.key,
  PreferredSizeWidget? appBar,
  Widget? body,
  Widget? floatingActionButton,
  FloatingActionButtonLocation? floatingActionButtonLocation,
  FloatingActionButtonAnimator? floatingActionButtonAnimator,
  List<Widget>? persistentFooterButtons,
  AlignmentDirectional persistentFooterAlignment =
      AlignmentDirectional.centerEnd,
  BoxDecoration? persistentFooterDecoration,
  Widget? drawer,
  DrawerCallback? onDrawerChanged,
  Widget? endDrawer,
  DrawerCallback? onEndDrawerChanged,
  Widget? bottomNavigationBar,
  Widget? bottomSheet,
  Color? backgroundColor,
  bool? resizeToAvoidBottomInset,
  bool primary = true,
  DragStartBehavior drawerDragStartBehavior = DragStartBehavior.start,
  bool extendBody = false,
  bool drawerBarrierDismissible = true,
  bool extendBodyBehindAppBar = false,
  Color? drawerScrimColor,
  Widget? Function(BuildContext, Animation<double>) bottomSheetScrimBuilder =
      _defaultBottomSheetScrimBuilder,
  double? drawerEdgeDragWidth,
  bool drawerEnableOpenDragGesture = true,
  bool endDrawerEnableOpenDragGesture = true,
  String? restorationId,
})
```

为 Material Design 组件创建一个可视化脚手架。

## 静态方法

### geometryOf

```dart
ValueListenable<ScaffoldGeometry> geometryOf(BuildContext context)
```

返回给定上下文最近的 [Scaffold] 祖先的 [ScaffoldGeometry] 对应的 [ValueListenable]。

[ValueListenable.value] 仅在绘制时可用。

系统保证会在使用新几何信息进行第一次绘制之前发送通知，但不保证在通知与下一次绘制之间会发生构建或布局过程。

给定上下文最近的 [Scaffold] 祖先可能会发生变化，例如当某个元素从一个 Scaffold 移动到另一个 Scaffold 时。对于使用此 listenable 的 [StatefulWidget]，[Scaffold] 祖先的变化会触发 [State.didChangeDependencies]。

监听 Scaffold 几何信息的典型模式是：在 [State.didChangeDependencies] 中调用 [Scaffold.geometryOf]，将返回值与之前的 listenable 进行比较；如果发生了变化，取消注册旧的监听器，并为新的 [ScaffoldGeometry] listenable 注册监听器。

### hasDrawer

```dart
bool hasDrawer(
  BuildContext context, {
  bool registerForUpdates = true,
})
```

最紧密包裹给定上下文的 Scaffold 是否拥有抽屉（drawer）。

如果在构建过程中使用此方法（例如用于决定是否显示"打开抽屉"按钮），请将 `registerForUpdates` 参数设置为 true。这样会与 [Scaffold] 建立一个 [InheritedWidget] 关系，使得客户端组件在 [hasDrawer] 的值变化时重建。

此方法可能开销较大（它会遍历元素树）。

另请参阅：

- [Scaffold.of]，提供对整个 [ScaffoldState] 对象的访问，通过它可以显示底部工作表等。

### maybeOf

```dart
ScaffoldState? maybeOf(BuildContext context)
```

从包裹给定上下文的最近一个此类实例中查找 [ScaffoldState]。

如果没有此类的实例包裹给定上下文，将返回 null。若要改为抛出异常，请使用 [of] 而非此函数。

此方法可能开销较大（它会遍历元素树）。

另请参阅：

- [of]，与此函数类似，但在没有实例包裹给定上下文时会抛出异常。其文档中还包含一些示例代码。

### of

```dart
ScaffoldState of(BuildContext context)
```

从包裹给定上下文的最近一个此类实例中查找 [ScaffoldState]。

如果没有此类的实例包裹给定上下文，在调试模式下会触发断言，在发布模式下会抛出异常。

此方法可能开销较大（它会遍历元素树）。

<callout-box>

[Scaffold.of] 函数的典型用法是在 [Scaffold] 子组件的 `build` 方法内调用它。

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold.of.0.dart#body}

</callout-box>

<callout-box>

当 [Scaffold] 实际上是在同一个 `build` 函数中创建的，`build` 函数的 `context` 参数无法用于查找该 [Scaffold]（因为在组件树中它位于被返回组件的"上方"）。在这种情况下，可以使用下面借助 [Builder] 的技巧，提供一个位于 [Scaffold]"下方"的新 [BuildContext] 作用域：

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold.of.1.dart#body}

</callout-box>

一个更高效的解决方案是将 build 函数拆分为多个组件。这样会引入一个新的上下文，你可以从中获取 [Scaffold]。在此方案中，你会有一个外层组件负责创建 [Scaffold]，其中填充了新的内层组件实例，然后在这些内层组件中使用 [Scaffold.of]。

一个不那么优雅但更省事的解决方案是为 [Scaffold] 指定一个 [GlobalKey]，然后使用 `key.currentState` 属性获取 [ScaffoldState]，而不是使用 [Scaffold.of] 函数。

如果作用域内没有 [Scaffold]，此函数将抛出异常。若要在没有 [Scaffold] 时返回 null，请改用 [maybeOf]。

## 实例属性

### appBar

显示在 Scaffold 顶部的应用栏。

### backgroundColor

作为整个 Scaffold 底层的 [Material] 组件的颜色。

默认为主题的 [ThemeData.scaffoldBackgroundColor]。

### body

Scaffold 的主要内容。

显示在 [appBar] 下方、环境 [MediaQuery] 的 [MediaQueryData.viewInsets] 底部之上，以及 [floatingActionButton] 和 [drawer] 之后。如果 [resizeToAvoidBottomInset] 为 false，则当屏幕键盘出现时 body 不会调整尺寸，即不会因 `viewInsets.bottom` 而内缩。

Scaffold body 中的组件会定位在应用栏与 Scaffold 底部之间可用空间的左上角。若要让此组件居中，可以考虑将其放入 [Center] 组件中并将该组件作为 body。若要让此组件扩展，可以考虑将其放入 [SizedBox.expand] 中。

如果你有一列组件，正常情况下能容纳在屏幕内，但在某些情况下可能溢出并需要滚动，可以考虑使用 [ListView] 作为 Scaffold 的 body。如果 body 本身就是一个可滚动列表，这也是一个不错的选择。

### bottomNavigationBar

显示在 Scaffold 底部的底部导航栏。

Snack bar 会从底部导航栏下方滑出，而底部工作表会堆叠在其上方。

[bottomNavigationBar] 渲染在 [persistentFooterButtons] 和 [body] 下方。

### bottomSheet

要显示的持久性底部工作表。

持久性底部工作表用于展示补充应用主要内容的信息。即使用户与应用的其他部分交互，持久性底部工作表也会保持可见。

与之密切相关的组件是模态底部工作表，它是菜单或对话框的替代方案，会阻止用户与应用的其余部分交互。可以使用 [showModalBottomSheet] 函数创建并显示模态底部工作表。

与 [showBottomSheet] 显示的持久性底部工作表不同，此底部工作表不是 [LocalHistoryEntry]，无法通过 Scaffold 应用栏的返回按钮关闭。

如果通过 [showBottomSheet] 创建的持久性底部工作表已经可见，必须先将其关闭，才能使用新的 [bottomSheet] 构建 Scaffold。

[bottomSheet] 的取值可以是任意组件。它实际上不太可能是 [BottomSheet]（后者用于 [showBottomSheet] 和 [showModalBottomSheet] 的实现）。通常它是一个包含 [Material] 的组件。

另请参阅：

- [showBottomSheet]，以可通过 Scaffold 返回按钮关闭的路由形式显示底部工作表。
- [showModalBottomSheet]，显示模态底部工作表。
- [BottomSheetThemeData]，可用于在使用 [BottomSheet] 时自定义底部工作表属性的默认值。

### bottomSheetScrimBuilder

用于构建在底部工作表打开时遮挡主要内容的组件的构建器。

该构建器接收当前 [BuildContext] 和一个 [Animation] 作为参数。[Animation] 的取值范围是 0.0 到 1.0，取决于底部工作表覆盖屏幕的程度。0.0 表示底部工作表覆盖屏幕 70% 时的状态，1.0 表示底部工作表完全覆盖屏幕时的状态。

如果此值为 null，则使用一个不可关闭、颜色为 [Colors.black] 的 [ModalBarrier]。该屏障会随底部工作表的打开和关闭做淡入淡出动画。

如果构建器返回 null，则不显示遮罩层。

### drawer

显示在 [body] 一侧的面板，在移动设备上通常是隐藏的。可以从左到右（[TextDirection.ltr]）或从右到左（[TextDirection.rtl]）滑动打开。

通常是 [Drawer]。

要打开抽屉，请使用 [ScaffoldState.openDrawer] 函数。

要关闭抽屉，可以使用 [ScaffoldState.closeDrawer]、[Navigator.pop]，或按键盘上的 Esc 键。

<callout-box>

要在移动端禁用抽屉边缘滑动手势，请将 [Scaffold.drawerEnableOpenDragGesture] 设置为 false。然后使用 [ScaffoldState.openDrawer] 打开抽屉，使用 [Navigator.pop] 关闭抽屉。

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold.drawer.0.dart#body}

</callout-box>

### drawerBarrierDismissible

是否可以通过点击屏障来关闭抽屉。

如果为 false，且指定了 [drawer]，则抽屉后方的屏障不会响应点击事件，因此抽屉会保持打开状态。

默认值为 true，此时用户点击屏障会关闭抽屉。

### drawerDragStartBehavior

{@macro material_ui.DrawerController.dragStartBehavior}

### drawerEdgeDragWidth

水平滑动会打开抽屉的区域宽度。

默认情况下，使用的值是 `MediaQuery.paddingOf(context)` 中对应环境 [TextDirection] 一侧的内边距值加上 20.0。这确保了带刘海设备的拖动区域不会被遮挡。例如，如果 `TextDirection.of(context)` 设置为 [TextDirection.ltr]，则会在 `MediaQuery.paddingOf(context).left` 的基础上加上 20.0。

### drawerEnableOpenDragGesture

决定 [Scaffold.drawer] 是否可以在移动端通过拖动手势打开。

在桌面平台上，抽屉不可拖动。

默认情况下，移动端启用拖动手势。

### drawerScrimColor

抽屉打开时用于遮挡主要内容的遮罩层颜色。

如果此值为 null，则使用 [DrawerThemeData.scrimColor]。如果该值也为 null，则默认为 [Colors.black54]。

### endDrawer

显示在 [body] 一侧的面板，在移动设备上通常是隐藏的。可以从右到左（[TextDirection.ltr]）或从左到右（[TextDirection.rtl]）滑动打开。

通常是 [Drawer]。

要打开抽屉，请使用 [ScaffoldState.openEndDrawer] 函数。

要关闭抽屉，可以使用 [ScaffoldState.closeEndDrawer]、[Navigator.pop]，或按键盘上的 Esc 键。

<callout-box>

要禁用抽屉边缘滑动手势，请将 [Scaffold.endDrawerEnableOpenDragGesture] 设置为 false。然后使用 [ScaffoldState.openEndDrawer] 打开抽屉，使用 [Navigator.pop] 关闭抽屉。

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold.end_drawer.0.dart#body}

</callout-box>

### endDrawerEnableOpenDragGesture

决定 [Scaffold.endDrawer] 是否可以在移动端通过手势打开。

在桌面平台上，抽屉不可拖动。

默认情况下，移动端启用拖动手势。

### extendBody

如果为 true，且指定了 [bottomNavigationBar] 或 [persistentFooterButtons]，则 [body] 会延伸到 Scaffold 的底部，而不仅仅延伸到 [bottomNavigationBar] 或 [persistentFooterButtons] 的顶部。

如果为 true，会在 Scaffold 的 [body] 上方添加一个底部内边距与 [bottomNavigationBar] 高度相匹配的 [MediaQuery] 组件。

当 [bottomNavigationBar] 具有非矩形形状时（例如 [CircularNotchedRectangle]，它会在栏的顶部边缘添加一个 [FloatingActionButton] 大小的缺口），此属性通常很有用。在这种情况下，指定 `extendBody: true` 可以确保 Scaffold 的 body 能透过底部导航栏的缺口显示出来。

另请参阅：

- [extendBodyBehindAppBar]，将 body 的高度延伸至 Scaffold 的顶部。

### extendBodyBehindAppBar

如果为 true，且指定了 [appBar]，则 [body] 的高度会延伸以包含应用栏的高度，且 body 的顶部会与应用栏的顶部对齐。

当应用栏的 [AppBar.backgroundColor] 不是完全不透明时，此属性会很有用。

此属性默认为 false。

另请参阅：

- [extendBody]，将 body 的高度延伸至 Scaffold 的底部。

### floatingActionButton

悬浮显示在 [body] 上方、右下角的按钮。

通常是 [FloatingActionButton]。

### floatingActionButtonAnimator

用于将 [floatingActionButton] 移动到新的 [floatingActionButtonLocation] 的动画器。

如果为 null，[ScaffoldState] 将使用默认动画器 [FloatingActionButtonAnimator.scaling]。

### floatingActionButtonLocation

负责决定 [floatingActionButton] 应放置的位置。

如果为 null，[ScaffoldState] 将使用默认位置 [FloatingActionButtonLocation.endFloat]。

### onDrawerChanged

当 [Scaffold.drawer] 打开或关闭时调用的可选回调。

### onEndDrawerChanged

当 [Scaffold.endDrawer] 打开或关闭时调用的可选回调。

### persistentFooterAlignment

[persistentFooterButtons] 在 [OverflowBar] 内的对齐方式。

默认为 [AlignmentDirectional.centerEnd]。

### persistentFooterButtons

显示在 Scaffold 底部的一组按钮。

通常是一个 [TextButton] 组件列表。即使 Scaffold 的 [body] 可以滚动，这些按钮也会持久保持可见。

这些组件会被包裹在一个 [OverflowBar] 中。

[persistentFooterButtons] 渲染在 [bottomNavigationBar] 上方、[body] 下方。

### persistentFooterDecoration

容纳 [persistentFooterButtons] 的容器的装饰。

默认情况下，此容器有一条由 [Divider.createBorderSide] 创建、宽度为 1.0 的顶部边框。

另请参阅：

- [persistentFooterButtons]，定义了在页脚中显示的按钮。
- [persistentFooterAlignment]，定义了页脚按钮的对齐方式。

### primary

此 Scaffold 是否显示在屏幕顶部。

如果为 true，[appBar] 的高度会增加屏幕状态栏的高度，即 [MediaQuery] 的顶部内边距。

如果为 true，在 iOS 和 macOS 上，点击状态栏会将应用的 [PrimaryScrollController] 滚动到顶部。

此属性的默认值与 [AppBar.primary] 的默认值一样，均为 true。

### resizeToAvoidBottomInset

如果为 true，[body] 和 Scaffold 的悬浮组件应调整自身尺寸以避开屏幕键盘，键盘高度由环境 [MediaQuery] 的 [MediaQueryData.viewInsets] 的 `bottom` 属性定义。

例如，如果 Scaffold 上方显示了屏幕键盘，可以调整 body 的尺寸以避免与键盘重叠，从而防止 body 内的组件被键盘遮挡。

默认为 true。

### restorationId

用于保存和恢复 [Scaffold] 状态的恢复 ID。

如果此值非空，Scaffold 会持久化并恢复 [drawer] 和 [endDrawer] 的打开或关闭状态。

此组件的状态会使用提供的恢复 ID，持久化保存在从周围 [RestorationScope] 获取的 [RestorationBucket] 中。

另请参阅：

- [RestorationManager]，其中解释了 Flutter 中状态恢复的工作原理。
