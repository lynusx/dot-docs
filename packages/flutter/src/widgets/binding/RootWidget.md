---
title: RootWidget
slug: RootWidget-class
---

用于组件树根节点的组件。

它暴露了一个 [attach] 方法，用于将组件树附加到 [BuildOwner] 上；该方法同时也会启动元素树。

由 [WidgetsBinding.attachRootWidget]（间接由 [runApp] 调用）用来启动应用。

## 构造函数

### new

```dart
const RootWidget({Key? key, Widget? child, String? debugShortDescription})
```

创建一个 [RootWidget]。

## 实例属性

### child

组件树中位于该组件下方的子组件。

{@macro flutter.widgets.ProxyWidget.child}

### debugShortDescription

供调试工具使用的、对该组件的简短描述。

## 实例方法

### attach

```dart
RootElement attach(BuildOwner owner, [RootElement? element])
```

膨胀（inflate）该组件并将其附加到给定的 [BuildOwner] 上。

若 `element` 为 null，该函数会创建一个新的元素；否则，会为给定的元素安排一次更新，使其切换为该组件。

由 [WidgetsBinding.attachToBuildOwner]（间接由 [runApp] 调用）用来启动应用。
