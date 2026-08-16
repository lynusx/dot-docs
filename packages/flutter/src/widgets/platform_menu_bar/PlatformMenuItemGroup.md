---
title: PlatformMenuItemGroup
slug: PlatformMenuItemGroup-class
---

这个类用于把其他菜单项分组，并在各分组之间用分隔线划分区块。

如果 [PlatformMenu] 中还有其他菜单项，会在该分组的前后添加可见的分隔线；若该分组位于菜单开头，则省略前面的分隔线，若位于末尾，则省略后面的分隔线。

## 构造函数

### new

```dart
const PlatformMenuItemGroup({required List<PlatformMenuItem> members})
```

创建一个 const 的 [PlatformMenuItemGroup]。

[members] 字段是必需的。

## 静态方法

### serialize

```dart
Iterable<Map<String, Object?>> serialize(
  PlatformMenuItem group,
  PlatformMenuDelegate delegate, {
  required MenuItemSerializableIdGenerator getId,
})
```

将给定的对象转换为 'flutter/menu' 通道所需的正确通道表示形式。

提供此 API 是为了让 [PlatformMenuItemGroup] 的实现者能够共用这一实现。

## 实例属性

### members

override
属于该菜单项分组的 [PlatformMenuItem] 成员。

如果分组中没有至少一个成员，将抛出断言异常。
