---
title: ShortcutRegistrar
slug: ShortcutRegistrar-class
---

一个持有 [ShortcutRegistry] 的组件，该 [ShortcutRegistry] 允许其后代添加、移除或替换快捷键。

该组件持有一个 [ShortcutRegistry]，以便其后代可以通过 [ShortcutRegistry.of] 或 [ShortcutRegistry.maybeOf] 找到它。

只要层级中位于该组件下方的某个组件获得了焦点，注册的快捷键就有效。

要向注册表添加快捷键，需调用 [ShortcutRegistry.of] 或 [ShortcutRegistry.maybeOf] 获取 [ShortcutRegistry]，然后使用 [ShortcutRegistry.addAll] 添加快捷键，该方法会返回一个 [ShortcutRegistryEntry]，在这些快捷键不再需要时必须调用 [ShortcutRegistryEntry.dispose] 释放它。

要替换或更新注册表中的快捷键，调用 [ShortcutRegistryEntry.replaceAll]。

要移除之前添加的快捷键，在 [ShortcutRegistry.addAll] 返回的 entry 上调用 [ShortcutRegistryEntry.dispose]。

## 构造函数

### new

```dart
const ShortcutRegistrar({Key? key, required Widget child})
```

创建一个 const [ShortcutRegistrar]。

[child] 参数是必需的。

## 实例属性

### child

该组件在树中的下级子组件。

{@macro flutter.widgets.ProxyWidget.child}
