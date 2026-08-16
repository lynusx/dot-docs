---
title: IOSSystemContextMenuItem
slug: IOSSystemContextMenuItem-class
---

描述一个将由 iOS 系统上下文菜单渲染、而非由 Flutter 自身渲染的上下文菜单按钮。

另请参阅：

- [SystemContextMenu]，一个可用于显示系统上下文菜单的组件。
- [IOSSystemContextMenuItemData]，它承担类似的角色，但处于 method channel 层面，并对应 method channel API 的要求。
- [ContextMenuButtonItem]，它为由 Flutter 绘制的上下文菜单承担类似的角色。

## 实例属性

### title

无 setter
向用户显示的文本。

对于某些内置菜单项，其标题始终由平台设置，因此不对外暴露。

## 实例方法

### getData

```dart
IOSSystemContextMenuItemData getData(
  WidgetsLocalizations localizations,
)
```

返回此类在 method channel 中使用的表示形式。
