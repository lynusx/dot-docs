---
title: ShortcutRegistry
slug: ShortcutRegistry-class
---

A class used by [ShortcutRegistrar] that allows adding or removing shortcut bindings by descendants of the [ShortcutRegistrar].

You can reach the nearest [ShortcutRegistry] using [of] and [maybeOf].

The registry may be listened to (with [addListener]/[removeListener]) for change notifications when the registered shortcuts change. Change notifications take place after the current frame is drawn, so that widgets that are not descendants of the registry can listen to it (e.g. in overlays).

## 构造函数

### new

```dart
ShortcutRegistry()
```

Creates an instance of [ShortcutRegistry].

## 静态方法

### maybeOf

```dart
ShortcutRegistry? maybeOf(BuildContext context)
```

Returns [ShortcutRegistry] of the [ShortcutRegistrar] that most tightly encloses the given [BuildContext].

If no [ShortcutRegistrar] widget encloses the given context, [maybeOf] will return null.

There is a default [ShortcutRegistrar] instance in [WidgetsApp], so if [WidgetsApp], [MaterialApp] or [CupertinoApp] are used, an additional [ShortcutRegistrar] isn't needed.

See also:

- [of], which is similar to this function, but returns a non-nullable result, and will throw an exception if it doesn't find a [ShortcutRegistrar] ancestor.

### of

```dart
ShortcutRegistry of(BuildContext context)
```

Returns the [ShortcutRegistry] that belongs to the [ShortcutRegistrar] which most tightly encloses the given [BuildContext].

If no [ShortcutRegistrar] widget encloses the context given, [of] will throw an exception in debug mode.

There is a default [ShortcutRegistrar] instance in [WidgetsApp], so if [WidgetsApp], [MaterialApp] or [CupertinoApp] are used, an additional [ShortcutRegistrar] isn't needed.

See also:

- [maybeOf], which is similar to this function, but will return null if it doesn't find a [ShortcutRegistrar] ancestor.

## 实例属性

### shortcuts
no setter
Gets the combined shortcut bindings from all contexts that are registered with this [ShortcutRegistry].

Listeners will be notified when the value returned by this getter changes.

Returns a copy: modifying the returned map will have no effect.

## 实例方法

### addAll

```dart
ShortcutRegistryEntry addAll(Map<ShortcutActivator, Intent> value)
```

Adds all the given shortcut bindings to this [ShortcutRegistry], and returns a entry for managing those bindings.

The entry should have [ShortcutRegistryEntry.dispose] called on it when these shortcuts are no longer needed. This will remove them from the registry, and invalidate the entry.

This method will assert in debug mode if another entry exists (i.e. hasn't been disposed of) that has already added a given shortcut.

If two equivalent, but different, [ShortcutActivator]s are added, all of them will be executed when triggered. For example, if both `SingleActivator(LogicalKeyboardKey.keyA)` and `CharacterActivator('a')` are added, then both will be executed when an "a" key is pressed.

See also:

- [ShortcutRegistryEntry.replaceAll], a function used to replace the set of shortcuts associated with a particular entry.
- [ShortcutRegistryEntry.dispose], a function used to remove the set of shortcuts associated with a particular entry.

