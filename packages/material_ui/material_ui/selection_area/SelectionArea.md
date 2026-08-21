---
title: SelectionArea
slug: SelectionArea-class
---

一个引入用户选区、并带有自适应选择控件的组件。

此组件创建了一个带有平台自适应选择控件的 [SelectableRegion]。

Flutter 组件默认不可选中。要为特定屏幕启用选择功能，可以考虑用 [SelectionArea] 包裹 [Route] 的 body。

[SelectionArea] 组件必须拥有一个包含 [MaterialLocalizations] delegate 的 [Localizations] 祖先；使用 [MaterialApp] 组件可以确保存在这样一个祖先。

<callout-box>

此示例展示了如何让一个屏幕变得可选中。

{@macro material_ui.dartpad_guide}

{@example /example/lib/selection_area/selection_area.0.dart#body}

</callout-box>

另请参阅：

- [SelectableRegion]，提供了选择系统的概览。
- [SelectableText]，为单段文本启用选择功能。
- [SelectionListener]，用于访问其所包裹的可选中子树的 [SelectionDetails]。

## 构造函数

### new

```dart
const SelectionArea({
  super.key,
  FocusNode? focusNode,
  TextSelectionControls? selectionControls,
  SelectableRegionContextMenuBuilder? contextMenuBuilder =
      _defaultContextMenuBuilder,
  TextMagnifierConfiguration? magnifierConfiguration,
  ValueChanged<SelectedContent?>? onSelectionChanged,
  required Widget child,
})
```

创建一个 [SelectionArea]。

如果 [selectionControls] 为 null，将使用平台特定的选择控件。

## 实例属性

### child

此选区所应用到的子组件。

{@macro flutter.widgets.ProxyWidget.child}

### contextMenuBuilder

{@macro flutter.widgets.EditableText.contextMenuBuilder}

如果未提供，将基于环境 [ThemeData.platform] 构建默认菜单。

<callout-box>

此示例展示了如何为 SelectionArea 中任意已选中的内容构建自定义上下文菜单。

{@macro material_ui.dartpad_guide}

{@example /example/lib/context_menu/selectable_region_toolbar_builder.0.dart#body}

</callout-box>

另请参阅：

- [AdaptiveTextSelectionToolbar]，默认构建的组件。

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### magnifierConfiguration

选区中放大镜的配置。

默认情况下，在 iOS 上构建 [CupertinoTextMagnifier]，在 Android 上构建 [TextMagnifier]，在其他所有平台上不构建任何内容。要禁用放大镜，可以考虑传入 [TextMagnifierConfiguration.disabled]。

{@macro flutter.widgets.magnifier.intro}

### onSelectionChanged

当已选中的内容发生变化时调用。

### selectionControls

用于构建选择手柄和工具栏的 delegate。

如果为 null，将使用平台特定的选择控件。
