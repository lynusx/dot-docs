---
title: SelectableRegion
slug: SelectableRegion-class
---

一个为用户选择操作提供区域的组件。

Flutter 组件默认不可选中。用 [SelectableRegion] 组件包裹某个组件子树后，子树中支持选择的组件即可被选中。例如，[Text] 组件会自动查找可选择区域以启用选择功能，而像 [RichText] 这样的组件则必须配置 [SelectionRegistrar] 和 [RichText.selectionColor]。用户可以通过鼠标或触摸手势选择被包裹的子树内容，例如按住鼠标左键并拖动经过多个组件进行选择，或在触摸设备上使用长按手势选中单词。

[SelectableRegion] 组件需要配置，尤其必须提供特定的 [selectionControls]。

来自 [material] 库的 [SelectionArea] 组件以平台特定的方式（例如在 Android 上使用 Material 工具栏，在 iOS 上使用 Cupertino 工具栏）配置了一个 [SelectableRegion]，因此使用该组件可能比直接使用 [SelectableRegion] 更简单。

## 选择系统概述

[SelectableRegion] 下的每个 [Selectable] 都可以被选中。它们会构成一个选择树结构来处理选择操作。

[SelectableRegion] 是对 [SelectionContainer] 的一层封装。它监听用户手势，并将相应的 [SelectionEvent] 发送给它创建的 [SelectionContainer]。

[SelectionContainer] 是一个单独的 [Selectable]，代表子树中的子 [Selectable] 处理 [SelectionEvent]。它通过自身的 [SelectionContainer.delegate] 创建一个 [SelectionRegistrarScope] 来收集子 [Selectable]，并将从父级 [SelectionRegistrar] 接收到的 [SelectionEvent] 发送给合适的子 [Selectable]。它为父级 [SelectionRegistrar] 创建了一层抽象，使其看起来像是在与单个 [Selectable] 交互。

由 [SelectableRegion] 创建的 [SelectionContainer] 是选择树的根节点。树中每个非叶子节点都是一个 [SelectionContainer]，叶子节点则是一个渲染对象实现了 [Selectable] 的叶子组件。它们通过 [SelectionContainer] 创建的 [SelectionRegistrarScope] 相互连接。

[SelectionContainer] 和叶子 [Selectable] 若想参与选择，都需要向 [SelectionContainer.maybeOf] 获取的 [SelectionRegistrar] 注册自身。传给 [SelectionContainer.maybeOf] 的 [BuildContext] 必须位于提供该注册器的 [SelectionContainer]、[SelectableRegion] 或 [SelectionArea] 之下的组件树中。

一个示例选择树结构如下：

{@tool snippet}

```dart
MaterialApp(
  home: SelectableRegion(
    selectionControls: materialTextSelectionControls,
    child: Scaffold(
      appBar: AppBar(title: const Text('Flutter Code Sample')),
      body: ListView(
        children: const <Widget>[
          Text('Item 0', style: TextStyle(fontSize: 50.0)),
          Text('Item 1', style: TextStyle(fontSize: 50.0)),
        ],
      ),
    ),
  ),
)
```

{@end-tool}

SelectionContainer (SelectableRegion) / \ / \ / \ Selectable \ ("Flutter Code Sample") \ \ SelectionContainer (ListView) / \ / \ / \ Selectable Selectable ("Item 0") ("Item 1")

## 让组件可被选中

一些叶子组件，例如 [Text]，已自动接好了全部选择逻辑，只要位于 [SelectableRegion] 之下就可以被选中。

要制作自定义的可选择组件，其渲染对象需要混入（mix in）[Selectable]，并实现处理 [SelectionEvent] 所需的 API，以及绘制相应的选择高亮效果。

该渲染对象还需要向 [SelectionRegistrar] 注册自身。在大多数情况下，可以使用 [SelectionRegistrant]，它会自动向 [SelectionContainer.maybeOf] 返回的注册器注册自身，如下例所示。

{@tool dartpad}
This sample demonstrates how to create an adapter widget that makes any child widget selectable.

** See code in examples/api/lib/material/selectable_region/selectable_region.0.dart **
{@end-tool}

## 复杂布局

默认情况下，选择顺序使用屏幕顺序。如果一组 [Selectable] 需要按不同方式进行选择，可以考虑用 [SelectionContainer] 包裹它们，以自定义其选择行为。

{@tool dartpad}
This sample demonstrates how to create a [SelectionContainer] that only allows selecting everything or nothing with no partial selection.

** See code in examples/api/lib/material/selection_container/selection_container.0.dart **
{@end-tool}

如果需要将一组组件排除在 [SelectableRegion] 的选择范围之外，可以考虑用 [SelectionContainer.disabled] 包裹这组组件。

{@tool dartpad}
This sample demonstrates how to disable selection for a Text in a Column.

** See code in examples/api/lib/material/selection_container/selection_container_disabled.0.dart **
{@end-tool}

要创建一个独立于父选择区域的选择系统，可以用另一个 [SelectableRegion] 包裹子树的一部分。子选择区域的选区不能扩展到其子树之外，父选择区域的选区也不能扩展到子选择区域内部。

## 选择状态

[SelectableRegion] 的 [SelectableRegionSelectionStatus] 用于表明该 [SelectableRegion] 是正在主动改变选区，还是已经完成选区。例如，在鼠标点击并拖动的过程中，[SelectableRegionSelectionStatus] 会被设为 [SelectableRegionSelectionStatus.changing]，而当鼠标释放后，状态会被设为 [SelectableRegionSelectionStatus.finalized]。

[SelectableRegion] 选择状态的默认值为 [SelectableRegionSelectionStatus.finalized]。

要获取父级 [SelectableRegion] 的 [SelectableRegionSelectionStatus]，可使用 [SelectableRegionSelectionStatusScope.maybeOf]，并从 [ValueListenable] 中取值。

也可以通过 [ValueListenable.addListener] 向 [SelectableRegionSelectionStatusScope.maybeOf] 返回的 [ValueListenable] 添加监听器，以监听 [SelectableRegionSelectionStatus] 的变化。在 Stateful 组件中，这通常在 [State.didChangeDependencies] 中完成。当不再需要时，请通过 [ValueListenable.removeListener] 移除监听器，通常在 Stateful 组件的 [State.dispose] 方法中执行。

## 测试

在测试中，可以通过伪造拖动事件（例如使用 [WidgetTester.dragFrom]）来选中一个区域，也可以向该区域内一个已指定 [GlobalKey] 的组件发送 intent，例如：

```dart
Actions.invoke(key.currentContext!, const SelectAllTextIntent(SelectionChangedCause.keyboard));
```

另请参阅：

- [SelectionArea]，它创建了一个带有平台自适应选择控件的 [SelectableRegion]。
- [SelectableText]，它为单段文本启用选择功能。
- [SelectionHandler]，其中包含处理来自 [SelectableRegion] 的选择事件的 API。
- [Selectable]，它提供了参与选择系统所需的 API。
- [SelectionRegistrar]，[Selectable] 需要订阅它才能接收选择事件。
- [SelectionContainer]，它收集子树中的可选择组件，并提供向收集到的组件分发选择事件的 API。
- [SelectionListener]，它使得可以访问其所包裹的可选择子树的 [SelectionDetails]。

## 构造函数

### new

```dart
const SelectableRegion({
  Key? key,
  SelectableRegionContextMenuBuilder? contextMenuBuilder,
  FocusNode? focusNode,
  TextMagnifierConfiguration magnifierConfiguration =
      TextMagnifierConfiguration.disabled,
  ValueChanged<SelectedContent?>? onSelectionChanged,
  required TextSelectionControls selectionControls,
  required Widget child,
})
```

创建一个新的 [SelectableRegion] 组件。

[selectionControls] 用于构建移动设备上的选择手柄和工具栏。

## 静态方法

### getSelectableButtonItems

```dart
List<ContextMenuButtonItem> getSelectableButtonItems({
  required SelectionGeometry selectionGeometry,
  required VoidCallback onCopy,
  required VoidCallback onSelectAll,
  required VoidCallback? onShare,
})
```

返回一组 [ContextMenuButtonItem]，代表当前平台默认选择菜单中的按钮。

例如，[SelectableRegion] 用它来生成上下文菜单的默认按钮。

另请参阅：

- [SelectableRegionState.contextMenuButtonItems]，它给出特定 SelectableRegion 的 [ContextMenuButtonItem]。
- [EditableText.getEditableButtonItems]，它扮演类似角色，但针对的是既可选择又可编辑的内容。
- [AdaptiveTextSelectionToolbar]，它构建工具栏本身，可通过 [AdaptiveTextSelectionToolbar.buttonItems] 接收一组 [ContextMenuButtonItem]。
- [AdaptiveTextSelectionToolbar.getAdaptiveButtons]，它根据给定的 [ContextMenuButtonItem] 为当前平台构建按钮组件。

## 实例属性

### child

此选择区域所应用的子组件。

{@macro flutter.widgets.ProxyWidget.child}

### contextMenuBuilder

{@macro flutter.widgets.EditableText.contextMenuBuilder}

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### magnifierConfiguration

此区域中选择操作所使用的放大镜配置。

默认情况下，[SelectableRegion] 的 [TextMagnifierConfiguration] 是禁用的。如果需要能够自动适配当前平台的 [SelectableRegion] 版本，可以考虑使用 [SelectionArea]。

{@macro flutter.widgets.magnifier.intro}

### onSelectionChanged

当选中内容发生变化时调用。

### selectionControls

用于构建移动设备上选择手柄和工具栏的委托。

[emptyTextSelectionControls] 全局变量提供了一个不含任何控件的默认 [TextSelectionControls] 实现。
