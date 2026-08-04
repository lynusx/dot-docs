---
title: MenuSerializableShortcut
slug: MenuSerializableShortcut-mixin
---

A mixin allowing a [ShortcutActivator] to provide data for serialization of the shortcut when sending to the platform.

This is meant for those who have written their own [ShortcutActivator] subclass, and would like to have it work for menus in a [PlatformMenuBar] as well.

Keep in mind that there are limits to the capabilities of the platform APIs, and not all kinds of [ShortcutActivator]s will work with them.

See also:

- [SingleActivator], a [ShortcutActivator] which implements this mixin.
- [CharacterActivator], another [ShortcutActivator] which implements this mixin.

## 实例方法

### serializeForMenu

```dart
ShortcutSerialization serializeForMenu()
```

Implement this in a [ShortcutActivator] subclass to allow it to be serialized for use in a [PlatformMenuBar].

