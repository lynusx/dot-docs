---
title: ShortcutManager
slug: ShortcutManager-class
---

A manager of keyboard shortcut bindings used by [Shortcuts] to handle key events.

The manager may be listened to (with [addListener]/[removeListener]) for change notifications when the shortcuts change.

Typically, a [Shortcuts] widget supplies its own manager, but in uncommon cases where overriding the usual shortcut manager behavior is desired, a subclassed [ShortcutManager] may be supplied.

## 构造函数

### new

```dart
ShortcutManager({
  Map<ShortcutActivator, Intent> shortcuts =
      const <ShortcutActivator, Intent>{},
  bool modal = false,
})
```

Constructs a [ShortcutManager].

## 实例属性

### modal
True if the [ShortcutManager] should not pass on keys that it doesn't handle to any key-handling widgets that are ancestors to this one.

Setting [modal] to true will prevent any key event given to this manager from being given to any ancestor managers, even if that key doesn't appear in the [shortcuts] map.

The net effect of setting [modal] to true is to return [KeyEventResult.skipRemainingHandlers] from [handleKeypress] if it does not exist in the shortcut map, instead of returning [KeyEventResult.ignored].

### shortcuts
no setter
Returns the shortcut map.

When the map is changed, listeners to this manager will be notified.

The returned map should not be modified.

## 实例方法

### handleKeypress

```dart
KeyEventResult handleKeypress(BuildContext context, KeyEvent event)
```

Handles a key press `event` in the given `context`.

If a key mapping is found, then the associated action will be invoked using the [Intent] activated by the [ShortcutActivator] in the [shortcuts] map, and the currently focused widget's context (from [FocusManager.primaryFocus]).

Returns a [KeyEventResult.handled] if an action was invoked, otherwise a [KeyEventResult.skipRemainingHandlers] if [modal] is true, or if it maps to a [DoNothingAction] with [DoNothingAction.consumesKey] set to false, and in all other cases returns [KeyEventResult.ignored].

In order for an action to be invoked (and [KeyEventResult.handled] returned), a [ShortcutActivator] must accept the given [KeyEvent], be mapped to an [Intent], the [Intent] must be mapped to an [Action], and the [Action] must be enabled.

