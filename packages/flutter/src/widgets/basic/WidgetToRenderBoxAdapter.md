---
title: WidgetToRenderBoxAdapter
slug: WidgetToRenderBoxAdapter-class
---

一个用于将特定 [RenderBox] 放置到组件树中的适配器。

给定的渲染对象在组件树中最多只能放置一次。该组件通过使用给定渲染对象对应的 [GlobalObjectKey] 作为自身的 key，来强制实施这一限制。

该组件在被卸载时会对 [renderBox] 调用 [RenderObject.dispose]。此后，[renderBox] 将无法再使用。如果有子节点被手动添加到 [renderBox] 中，必须在 [onUnmount] 回调中将它们释放。

## 构造函数

### new

```dart
WidgetToRenderBoxAdapter({
  required RenderBox renderBox,
  VoidCallback? onBuild,
  VoidCallback? onUnmount,
})
```

创建一个用于将特定 [RenderBox] 放置到组件树中的适配器。

## 实例属性

### onBuild

在可以安全更新该渲染盒子及其后代时调用。如果你在此回调调用范围之外更新该组件下的 RenderObject 子树，诸如命中测试之类的功能将会失效，因为此时组件树处于脏（dirty）状态。

### onUnmount

在可以安全释放那些手动添加到 [renderBox] 中的子节点时调用。

不要释放 [renderBox] 本身，因为框架会自动释放它。不过，在此过程中，框架会检查 [renderBox] 的所有子节点是否也已被释放。通常，子 [RenderObject] 会在对应的 [Element] 被卸载时由该 Element 负责释放。但是，手动添加的子渲染对象没有对应的 [Element] 来管理其生命周期，因此需要在这里手动释放。

另请参阅：

- [RenderObjectElement.unmount]，在释放其渲染对象之前会调用此回调。
- [RenderObject.dispose]，指示渲染对象释放其可能持有的任何资源。

### renderBox

要放置到组件树中的渲染盒子。

该组件会取得该渲染对象的所有权。当它被卸载时，也会调用 [RenderObject.dispose]。
