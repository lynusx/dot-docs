---
title: ShortcutRegistryEntry
slug: ShortcutRegistryEntry-class
---

由 [ShortcutRegistry.addAll] 返回的 entry，供调用方识别其通过 [ShortcutRegistrar] 在 [ShortcutRegistry] 中注册的快捷键。

当该 entry 不再需要时，应调用 [dispose]，之后不应再使用该 entry。

## 实例属性

### registry

签发该 entry 的 [ShortcutRegistry]。

## 实例方法

### dispose

```dart
void dispose()
```

在该 entry 不再需要时调用。

调用该方法会将与该 [ShortcutRegistryEntry] 关联的所有快捷键从 [registry] 中移除。

### replaceAll

```dart
void replaceAll(Map<ShortcutActivator, Intent> value)
```

替换创建该 entry 所属的 [ShortcutRegistry] 中给定的快捷键绑定。

若已存在另一个尚未释放的 [ShortcutRegistryEntry] 添加过相同的快捷键，该方法会在调试模式下触发断言。

若该 entry 已被释放，也会触发断言。

若添加了两个等价但不同的 [ShortcutActivator]，触发时它们都会被执行。例如，若同时添加了 `SingleActivator(LogicalKeyboardKey.keyA)` 和 `CharacterActivator('a')`，那么按下"a"键时两者都会被执行。
