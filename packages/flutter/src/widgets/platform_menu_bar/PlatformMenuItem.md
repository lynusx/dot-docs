---
title: PlatformMenuItem
slug: PlatformMenuItem-class
---

这个类用于表示没有子菜单（不像 [PlatformMenu] 那样）、但可以被选中的 [PlatformMenuItem]。

这些 [PlatformMenuItem] 是菜单项树的叶子节点，当用户点击它们、或通过可选的键盘快捷键（[shortcut]）选中它们时，会调用 [onSelected]。

另请参阅：

- [PlatformMenu]：会打开子菜单的菜单项。

## 构造函数

### new

```dart
const PlatformMenuItem({
  required String label,
  String? tooltip,
  MenuSerializableShortcut? shortcut,
  VoidCallback? onSelected,
  Intent? onSelectedIntent,
})
```

创建一个 const 的 [PlatformMenuItem]。

[label] 属性是必需的。

## 静态方法

### serialize

```dart
Map<String, Object?> serialize(
  PlatformMenuItem item,
  PlatformMenuDelegate delegate,
  MenuItemSerializableIdGenerator getId,
)
```

将给定的 [PlatformMenuItem] 转换为 'flutter/menu' 方法通道中 'Menu.SetMenu' 方法所接受的数据结构。

提供此 API 是为了让 [PlatformMenuItem] 的实现者能够共用这一实现。

## 实例属性

### descendants

无 setter
返回该菜单项的所有后代 [PlatformMenuItem]。

如果这类菜单项没有后代，则返回空列表。

### label

渲染菜单项时使用的必需标签。

### members

无 setter
如果该菜单项是像 [PlatformMenuItemGroup] 这样的"分组"菜单项，则返回其成员列表。

默认为空列表。

### onClose

无 setter
如果平台针对该菜单项向平台菜单发送 "Menu.closed" 方法调用，则返回要调用的回调（如果有的话）。

只有带子菜单的菜单项才会触发此回调。

默认实现返回 null。

### onOpen

无 setter
如果平台针对该菜单项向平台菜单发送 "Menu.opened" 方法调用，则返回要调用的回调（如果有的话）。

只有带子菜单的菜单项才会触发此回调。

默认实现返回 null。

### onSelected

一个可选回调，在选中该 [PlatformMenuItem] 时调用。

[onSelected] 与 [onSelectedIntent] 最多只能设置一个。如果两者都未设置，该菜单项将被禁用。

### onSelectedIntent

一个可选 intent，在选中该 [PlatformMenuItem] 时触发。

[onSelected] 与 [onSelectedIntent] 最多只能设置一个。如果两者都未设置，该菜单项将被禁用。

### shortcut

用于选中该 [PlatformMenuItem] 的可选快捷键。

只有在设置了 [onSelected] 时，此快捷键才会生效。

### tooltip

可选的工具提示文本。

当用户将鼠标悬停在菜单项上时会显示此文本。

如果为 null，则不显示工具提示。

## 实例方法

### toChannelRepresentation

```dart
Iterable<Map<String, Object?>> toChannelRepresentation(
  PlatformMenuDelegate delegate, {
  required MenuItemSerializableIdGenerator getId,
})
```

将该菜单项转换为适合通过 [DefaultPlatformMenuDelegate] 所使用的默认 "flutter/menu" 通道发送的映射（map）表示形式。

`delegate` 是发起此次序列化请求的 [PlatformMenuDelegate]。

`getId` 参数是一个 [MenuItemSerializableIdGenerator] 函数，用于为每个菜单项生成唯一 ID，该 ID 会写入菜单项数据的 "id" 字段中返回。
