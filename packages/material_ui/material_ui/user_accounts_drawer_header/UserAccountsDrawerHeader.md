---
title: UserAccountsDrawerHeader
slug: UserAccountsDrawerHeader-class
---

一个用于标识应用用户的 Material Design [Drawer] 页眉。

祖先节点中必须有一个 [Material] 组件。

另请参阅：

- [DrawerHeader]，用于不显示用户账户的抽屉页眉。
- <https://material.io/design/components/navigation-drawer.html#anatomy>

## 构造函数

### new

```dart
const UserAccountsDrawerHeader({
  super.key,
  Decoration? decoration,
  EdgeInsetsGeometry? margin = const EdgeInsets.only(bottom: 8.0),
  Widget? currentAccountPicture,
  List<Widget>? otherAccountsPictures,
  Size currentAccountPictureSize = const Size.square(72.0),
  Size otherAccountsPicturesSize = const Size.square(40.0),
  required Widget? accountName,
  required Widget? accountEmail,
  VoidCallback? onDetailsPressed,
  Color arrowColor = Colors.white,
})
```

创建一个 Material Design 抽屉页眉。

祖先节点中必须有一个 [Material] 组件。

## 实例属性

### accountEmail

一个表示用户当前账户邮箱地址的组件。显示在左侧，位于 [accountName] 下方。

### accountName

一个表示用户当前账户名称的组件。显示在左侧，位于 [currentAccountPicture] 下方。

### arrowColor

箭头图标的 [Color]。

### currentAccountPicture

放置在左上角、表示当前用户账户的组件。通常是一个 [CircleAvatar]。

### currentAccountPictureSize

[currentAccountPicture] 的大小。

### decoration

页眉的背景。如果 decoration 为 null，则使用一个背景颜色设为当前主题 primaryColor 的 [BoxDecoration]。

### margin

抽屉页眉周围的外边距。

### onDetailsPressed

包含 [accountName] 和 [accountEmail] 的水平区域被点击时调用的回调。

### otherAccountsPictures

一组表示当前用户其他账户的组件。最多三个此类组件会以一行的形式排列在页眉的右上角。通常是一组 [CircleAvatar] 组件。

### otherAccountsPicturesSize

[otherAccountsPicturesSize] 中每个组件的大小。
