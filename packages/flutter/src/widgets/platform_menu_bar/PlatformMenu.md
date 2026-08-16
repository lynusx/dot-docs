---
title: PlatformMenu
slug: PlatformMenu-class
---

用于表示带有子菜单的菜单项的类。

另请参阅：

- [PlatformMenuItem]，用于表示 [PlatformMenuBar] 中叶子菜单项的类。

## 构造函数

### new

```dart
const PlatformMenu({
  required String label,
  String? tooltip,
  VoidCallback? onOpen,
  VoidCallback? onClose,
  required List<PlatformMenuItem> menus,
})
```

创建一个 const 的 [PlatformMenu]。

[label] 和 [menus] 字段是必需的。

## 静态方法

### getDescendants

```dart
List<PlatformMenuItem> getDescendants(PlatformMenu item)
```

返回给定 item 的所有后代。

提供此 API 的目的是让 [PlatformMenu] 的实现者可以共享此实现。

### serialize

```dart
Map<String, Object?> serialize(
  PlatformMenu item,
  PlatformMenuDelegate delegate,
  MenuItemSerializableIdGenerator getId,
)
```

将给定的对象转换为 'flutter/menu' 通道所需的正确通道表示形式。

提供此 API 的目的是让 [PlatformMenu] 的实现者可以共享此实现。

## 实例属性

### descendants

override
无 setter
返回此 item 的所有后代 [PlatformMenuItem]。

### menus

由此菜单项打开的子菜单中的各个菜单项。

如果该列表为空，则此 [PlatformMenu] 会被禁用。
