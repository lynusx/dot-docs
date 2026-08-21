---
title: MenuAnchor
slug: MenuAnchor-class
---

一个组件，用于标记一组子菜单的"锚点"，定义用于定位菜单的矩形区域，既可以通过明确的位置指定，也可以通过对齐方式指定。

使用 [MenuBar] 或 [SubmenuButton] 创建菜单时不需要 [MenuAnchor]，因为它们内部已经自带了这一层。

[MenuAnchor] 是比 [MenuBar] 层级稍低一些的接口，用于 [MenuBar] 不适用的场景，或用于构建带有子菜单的组件或屏幕区域。

要以编程方式控制 [MenuAnchor]（例如打开、关闭它，或检查其状态），可以获取与其关联的 [MenuController]。使用 `MenuController.maybeOf(BuildContext context)` 即可获取给定 [BuildContext] 最近的 [MenuAnchor] 祖先所对应的控制器。有关 [MenuController] 的更详细用法，请参阅其类文档。

<callout-box>

此示例展示了如何使用 [MenuAnchor] 包裹一个按钮，并从该按钮打开级联菜单。此示例还展示了如何使用 [onAnimationStatusChanged] 追踪动画状态并切换菜单。

{@macro material_ui.dartpad_guide}

{@example /example/lib/menu_anchor/menu_anchor.0.dart#body}

</callout-box>

<callout-box>

此示例展示了如何使用 [MenuAnchor] 在视图的某个区域中创建级联上下文菜单，菜单会显示在用户按住 Ctrl 键点击鼠标的位置。[anchorTapClosesMenu] 属性设置为 true，因此点击 [MenuAnchor] 区域会关闭菜单。

{@macro material_ui.dartpad_guide}

{@example /example/lib/menu_anchor/menu_anchor.1.dart#body}

</callout-box>

<callout-box>

此示例演示了使用 [MenuAnchor] 组件实现的一个简化的级联菜单。

{@macro material_ui.dartpad_guide}

{@example /example/lib/menu_anchor/menu_anchor.3.dart#body}

</callout-box>

[MenuStyle.visualDensity] 设置只影响水平内边距，且不会使其变为负值。垂直内边距完全不受影响。

## 构造函数

### new

```dart
const MenuAnchor({
  super.key,
  MenuController? controller,
  FocusNode? childFocusNode,
  MenuStyle? style,
  Offset? alignmentOffset = Offset.zero,
  EdgeInsetsGeometry? reservedPadding,
  LayerLink? layerLink,
  Clip clipBehavior = Clip.hardEdge,
  bool anchorTapClosesMenu = false,
  bool consumeOutsideTap = false,
  VoidCallback? onOpen,
  VoidCallback? onClose,
  bool crossAxisUnconstrained = true,
  bool useRootOverlay = false,
  bool animated = false,
  ValueChanged<AnimationStatus>? onAnimationStatusChanged,
  required List<Widget> menuChildren,
  MenuAnchorChildBuilder? builder,
  Widget? child,
})
```

创建一个 const 的 [MenuAnchor]。

[menuChildren] 参数是必需的。

## 实例属性

### alignmentOffset

{@template material_ui.MenuAnchor.alignmentOffset}
菜单相对于对齐原点的偏移量，该原点由 [style] 属性上的 [MenuStyle.alignment] 以及所处的 [Directionality] 决定。

用此属性来调整菜单的位置。

增大 [alignmentOffset] 的 [Offset.dy] 值会使菜单位置向下移动。

如果 [style] 中的 [MenuStyle.alignment] 不是 [AlignmentDirectional]（例如是 [Alignment]），则增大 [alignmentOffset] 的 [Offset.dx] 值会使菜单位置向右移动。

如果 [style] 中的 [MenuStyle.alignment] 是 [AlignmentDirectional]，则在 [TextDirection.ltr] 的 [Directionality] 下，增大 [alignmentOffset] 的 [Offset.dx] 值会使菜单位置向右移动；在 [TextDirection.rtl] 的方向性下，增大 [alignmentOffset] 的 [Offset.dx] 值会使菜单位置向左移动。

默认值为 [Offset.zero]。
{@endtemplate}

### anchorTapClosesMenu

点击锚点区域时是否关闭菜单。

对于由可切换菜单显隐的按钮打开的菜单，如果菜单打开时点击该按钮，按钮应关闭菜单。但如果 [anchorTapClosesMenu] 为 true，菜单会先关闭，然后（意料之外地）立即重新打开。这是因为点击按钮时，由于该按钮被视为处于菜单系统"外部"，菜单会在调用 `onPressed` 或 `onTap` 处理函数之前先关闭，随后按钮（发现菜单已关闭）会立即重新打开菜单。最终结果是用户会觉得点击按钮没有任何效果。因此，对于由按钮触发的菜单，此值通常为 false，这样菜单锚点区域会被视为处于菜单系统"内部"，只有调用 [MenuController.close] 时菜单才会关闭。

对于使用 [MenuController.open] 的 `position` 参数定位的菜单，通常希望点击锚点总能关闭菜单，因为用户一般不会将锚点区域视为菜单系统的一部分。这种情况下 [anchorTapClosesMenu] 应设为 true。

默认值为 false。

### animated

此组件打开或关闭子菜单时是否使用动画。

默认值为 false。

### builder

此 [MenuAnchor] 所包裹的组件。

通常是一个按钮，通过对传给构建器的 `controller` 调用 [MenuController.open] 来打开菜单。

如果未提供，则 [MenuAnchor] 会采用其父组件为它分配的大小。

如果提供了此参数，每次菜单打开或关闭时都会调用该构建器。

### child

传给 [builder] 的可选子组件。

如果组件树中有一部分是在 [builder] 中构建的，且不依赖于传给 [builder] 的 `controller` 或 `context`，则可以提供此子组件。这样效率更高，因为当那些依赖项变化时，Flutter 无需重建此子组件。

### childFocusNode

[childFocusNode] 属性是一个可选的 [FocusNode]，也与打开菜单的 [child] 或 [builder] 组件相关联。

如果用方向键将键盘焦点从子菜单移出，该焦点节点应附加到应该获得焦点的组件上。

如果未提供，则菜单打开时通过键盘从菜单遍历回控制按钮的功能会被禁用。

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

默认值为 [Clip.hardEdge]。

### consumeOutsideTap

关闭菜单的点击事件是否允许继续参与手势竞技场。

如果为 false，则在菜单打开时点击菜单外部既会关闭菜单，也会让该点击事件参与手势竞技场。如果为 true，则只会关闭菜单，点击事件会被消耗掉。

默认值为 false。

### controller

一个可选的控制器，允许从其他组件打开和关闭菜单。

### crossAxisUnconstrained

决定菜单面板是否可以被 [UnconstrainedBox] 包裹，从而使面板按其"自然"尺寸渲染。

默认值为 true，这样开发者可以按菜单面板应有的尺寸渲染。当设置为 false 时，适用于菜单面板需要在主轴和交叉轴上都受约束的场景，例如 [DropdownMenu]。

### layerLink

一个可选的 [LayerLink]，用于将菜单附着到此 [MenuAnchor] 所包裹的组件上。

提供此参数后，如果此 [MenuAnchor] 所包裹的组件因视图边距变化而移动，菜单会跟随移动。

### menuChildren

一个子组件列表，包含此 [MenuAnchor] 所包裹菜单的内容菜单项。

{@macro material_ui.MenuBar.shortcuts_note}

### onAnimationStatusChanged

一个可选回调，在菜单打开和关闭动画期间 [AnimationStatus] 发生变化时调用。

如果 [animated] 为 false，此回调只会在菜单打开时以 [AnimationStatus.completed] 调用一次，在菜单关闭时以 [AnimationStatus.dismissed] 调用一次。

此回调提供了一种判断菜单正在打开还是正在关闭的方式。这是必要的，因为 [MenuController.isOpen] 属性在打开中、已打开和关闭中这几个阶段始终为 true，因此单凭它无法判断当前的动画方向。

<callout-box>

此示例展示了如何使用 [onAnimationStatusChanged] 回调创建一个可在打开和关闭之间切换的 [MenuAnchor]。

```dart
MenuAnchor(
  animated: true,
  onAnimationStatusChanged: (AnimationStatus status) {
    // 通常 animationStatus 会存储在 State 对象中。
    animationStatus = status;
  },
  menuChildren: <Widget>[MenuItemButton(onPressed: () {}, child: const Text('Menu Item'))],
  builder: (BuildContext context, MenuController controller, Widget? child) {
    return IconButton(
      onPressed: () {
        if (animationStatus.isForwardOrCompleted) {
          controller.close();
        } else {
          controller.open();
        }
      },
      icon: const Icon(Icons.more_vert),
    );
  },
);
```

</callout-box>

默认值为 null。

### onClose

菜单关闭完成时调用的回调。

默认值为 null。

### onOpen

菜单开始打开时调用的回调。

默认值为 null。

### reservedPadding

安全区域边缘与菜单面板之间的内边距。

默认值为 EdgeInsets.all(8)。

### style

定义菜单栏视觉属性的 [MenuStyle]。

菜单的颜色和尺寸可通过 [MenuStyle] 控制。

默认值为环境中的 [MenuThemeData.style]。

### useRootOverlay

{@macro flutter.widgets.RawMenuAnchor.useRootOverlay}

默认值为 false。
