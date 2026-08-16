---
title: MenuSerializableShortcut
slug: MenuSerializableShortcut-mixin
---

一个 mixin，使 [ShortcutActivator] 能够在向平台发送快捷键时，提供用于序列化该快捷键的数据。

此 mixin 适用于那些编写了自己的 [ShortcutActivator] 子类、并希望该子类也能在 [PlatformMenuBar] 的菜单中正常工作的开发者。

请注意，平台 API 的能力是有限的，并非所有类型的 [ShortcutActivator] 都能与之配合使用。

另请参阅：

- [SingleActivator]，一个实现了此 mixin 的 [ShortcutActivator]。
- [CharacterActivator]，另一个实现了此 mixin 的 [ShortcutActivator]。

## 实例方法

### serializeForMenu

```dart
ShortcutSerialization serializeForMenu()
```

在 [ShortcutActivator] 子类中实现此方法，以便将其序列化，用于 [PlatformMenuBar] 中。
