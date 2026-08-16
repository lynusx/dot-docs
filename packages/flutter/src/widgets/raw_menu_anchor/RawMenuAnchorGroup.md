---
title: RawMenuAnchorGroup
slug: RawMenuAnchorGroup-class
---

创建一个始终可见、不在 [OverlayPortal] 中显示的菜单锚点。

[RawMenuAnchorGroup] 可用于创建处理外部点击和键盘快捷键的菜单栏，但它不定义默认的焦点或键盘遍历行为，以提供更大的灵活性。

将 [MenuController] 传给 [RawMenuAnchorGroup] 时：

- [MenuController.open] 不起作用。
- [MenuController.close] 会关闭所有已打开的子 [RawMenuAnchor]。
- [MenuController.isOpen] 反映是否有任意子 [RawMenuAnchor] 处于打开状态。

必须提供 [child]。

{@tool dartpad}

本示例使用 [RawMenuAnchorGroup] 构建了一个带四个子菜单的菜单栏。将鼠标悬停在某个菜单项上会打开其对应的子菜单。选中某个菜单项会关闭菜单并更新已选中项的文本。

** See code in examples/api/lib/widgets/raw_menu_anchor/raw_menu_anchor.1.dart **
{@end-tool}

另请参阅：

- [MenuBar]：用标准布局、语义和焦点管理包裹本组件。
- [MenuAnchor]：遵循 Material Design 规范的菜单锚点。
- [RawMenuAnchor]：定义附加悬浮子菜单区域的组件。

## 构造函数

### new

```dart
const RawMenuAnchorGroup({
  Key? key,
  required Widget child,
  required MenuController controller,
})
```

创建一个 [RawMenuAnchorGroup]。

## 实例属性

### child

由 [RawMenuAnchorGroup] 显示的子组件。

要从 [child] 中访问 [MenuController]，把该子组件放进一个构建器中并调用 [MenuController.maybeOf]。

### controller

一个 [MenuController]，允许从其他组件关闭该菜单。
