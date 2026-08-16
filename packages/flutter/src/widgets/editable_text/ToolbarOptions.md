---
title: ToolbarOptions
slug: ToolbarOptions-class
---

[EditableText] 的工具栏配置。

工具栏是用户右键点击或长按 [EditableText] 时弹出的上下文菜单，包含几个选项：剪切、复制、粘贴和全选。

[EditableText] 及其派生组件都有各自默认的 [ToolbarOptions]。如果想显式控制工具栏选项，可以创建自定义的 [ToolbarOptions]。

## 构造函数

### new

```dart
const ToolbarOptions({
  bool copy = false,
  bool cut = false,
  bool paste = false,
  bool selectAll = false,
})
```

使用给定的选项创建一个工具栏配置。

未显式设置的所有选项默认均为 false。

## 静态属性

### empty

一个不启用任何选项的 [ToolbarOptions] 实例。

## 实例属性

### copy

是否在工具栏中显示复制选项。

默认为 false。

### cut

是否在工具栏中显示剪切选项。

如果 [EditableText.readOnly] 设置为 true，剪切选项将始终被禁用。

默认为 false。

### paste

是否在工具栏中显示粘贴选项。

如果 [EditableText.readOnly] 设置为 true，粘贴选项将始终被禁用。

默认为 false。

### selectAll

是否在工具栏中显示全选选项。

默认为 false。
