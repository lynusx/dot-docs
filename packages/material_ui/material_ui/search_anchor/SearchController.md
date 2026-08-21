---
title: SearchController
slug: SearchController-class
---

一个用于管理 [SearchAnchor] 创建的搜索视图的控制器。

[SearchController] 用于在菜单创建后对其进行控制，提供 [openView] 和 [closeView] 等方法，也可以控制输入框中的文本。

要监听搜索视图打开/关闭的状态变化，请提供 [SearchAnchor.viewOnOpen] 和/或 [SearchAnchor.viewOnClose] 回调。

另请参阅：

- [SearchAnchor]，定义一个用于打开搜索视图区域的组件。
- [TextEditingController]，用于可编辑文本框的控制器。

## 实例属性

### isAttached

无设置器
此控制器是否已关联搜索锚点。

### isOpen

无设置器
关联的搜索视图当前是否处于打开状态。

## 实例方法

### closeView

```dart
void closeView(String? selectedText)
```

关闭与此搜索控制器关联的搜索视图。

如果提供了 `selectedText`，则控制器的文本值会被设为 `selectedText`。

### openView

```dart
void openView()
```

打开与此控制器关联的搜索视图。
