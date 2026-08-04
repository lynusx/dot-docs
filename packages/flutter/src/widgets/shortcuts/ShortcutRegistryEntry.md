---
title: ShortcutRegistryEntry
slug: ShortcutRegistryEntry-class
---

A entry returned by [ShortcutRegistry.addAll] that allows the caller to identify the shortcuts they registered with the [ShortcutRegistry] through the [ShortcutRegistrar].

When the entry is no longer needed, [dispose] should be called, and the entry should no longer be used.

## 实例属性

### registry
The [ShortcutRegistry] that this entry was issued by.

## 实例方法

### dispose

```dart
void dispose()
```

Called when the entry is no longer needed.

Call this will remove all shortcuts associated with this [ShortcutRegistryEntry] from the [registry].

### replaceAll

```dart
void replaceAll(Map<ShortcutActivator, Intent> value)
```

Replaces the given shortcut bindings in the [ShortcutRegistry] that this entry was created from.

This method will assert in debug mode if another [ShortcutRegistryEntry] exists (i.e. hasn't been disposed of) that has already added a given shortcut.

It will also assert if this entry has already been disposed.

If two equivalent, but different, [ShortcutActivator]s are added, all of them will be executed when triggered. For example, if both `SingleActivator(LogicalKeyboardKey.keyA)` and `CharacterActivator('a')` are added, then both will be executed when an "a" key is pressed.

