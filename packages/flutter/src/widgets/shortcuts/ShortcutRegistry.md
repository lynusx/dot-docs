---
title: ShortcutRegistry
slug: ShortcutRegistry-class
---

供 [ShortcutRegistrar] 使用的类，允许 [ShortcutRegistrar] 的后代添加或移除快捷键绑定。

可以使用 [of] 和 [maybeOf] 获取最近的 [ShortcutRegistry]。

可以通过（[addListener]/[removeListener]）监听该注册表，以在已注册的快捷键发生变化时接收变更通知。变更通知在当前帧绘制完成后才会发出，以便非该注册表后代的组件（例如 overlay 中的组件）也能监听到它。

## 构造函数

### new

```dart
ShortcutRegistry()
```

创建一个 [ShortcutRegistry] 实例。

## 静态方法

### maybeOf

```dart
ShortcutRegistry? maybeOf(BuildContext context)
```

返回最紧密包裹给定 [BuildContext] 的 [ShortcutRegistrar] 所对应的 [ShortcutRegistry]。

若没有 [ShortcutRegistrar] 组件包裹给定的 context，[maybeOf] 将返回 null。

[WidgetsApp] 中有一个默认的 [ShortcutRegistrar] 实例，因此若使用了 [WidgetsApp]、[MaterialApp] 或 [CupertinoApp]，则不需要额外的 [ShortcutRegistrar]。

另请参阅：

- [of]，与该函数类似，但返回不可空的结果，若找不到 [ShortcutRegistrar] 祖先则会抛出异常。

### of

```dart
ShortcutRegistry of(BuildContext context)
```

返回最紧密包裹给定 [BuildContext] 的 [ShortcutRegistrar] 所属的 [ShortcutRegistry]。

若没有 [ShortcutRegistrar] 组件包裹给定的 context，[of] 会在调试模式下抛出异常。

[WidgetsApp] 中有一个默认的 [ShortcutRegistrar] 实例，因此若使用了 [WidgetsApp]、[MaterialApp] 或 [CupertinoApp]，则不需要额外的 [ShortcutRegistrar]。

另请参阅：

- [maybeOf]，与该函数类似，但若找不到 [ShortcutRegistrar] 祖先则返回 null。

## 实例属性

### shortcuts

无 setter
获取该 [ShortcutRegistry] 中所有已注册上下文合并后的快捷键绑定。

当该 getter 返回的值发生变化时，监听器会收到通知。

返回的是一份副本：修改返回的映射不会产生任何效果。

## 实例方法

### addAll

```dart
ShortcutRegistryEntry addAll(Map<ShortcutActivator, Intent> value)
```

将给定的所有快捷键绑定添加到该 [ShortcutRegistry] 中，并返回一个用于管理这些绑定的 entry。

当这些快捷键不再需要时，应在该 entry 上调用 [ShortcutRegistryEntry.dispose]，这会将它们从注册表中移除并使该 entry 失效。

若已存在另一个尚未释放的 entry 添加过相同的快捷键，该方法会在调试模式下触发断言。

若添加了两个等价但不同的 [ShortcutActivator]，触发时它们都会被执行。例如，若同时添加了 `SingleActivator(LogicalKeyboardKey.keyA)` 和 `CharacterActivator('a')`，那么按下"a"键时两者都会被执行。

另请参阅：

- [ShortcutRegistryEntry.replaceAll]，用于替换与特定 entry 关联的快捷键集合的函数。
- [ShortcutRegistryEntry.dispose]，用于移除与特定 entry 关联的快捷键集合的函数。
