---
title: PopupMenuDivider
slug: PopupMenuDivider-class
---

Material Design 弹出菜单中的一条水平分隔线。

此组件对 [Divider] 进行了改造，以便在弹出菜单中使用。

另请参阅：

- [PopupMenuItem]，此组件用于分隔的菜单项种类。
- [showMenu]，在给定位置动态显示弹出菜单的方法。
- [PopupMenuButton]，点击后会自动显示菜单的 [IconButton]。

## 构造函数

### new

```dart
const PopupMenuDivider({
  super.key,
  double height = _kMenuDividerHeight,
  double? thickness,
  double? indent,
  double? endIndent,
  BorderRadiusGeometry? radius,
  Color? color,
})
```

为弹出菜单创建一条水平分隔线。

默认情况下，分隔线的高度为 16 个逻辑像素。

## 实例属性

### color

{@macro material_ui.Divider.color}

<callout-box>

```dart
const PopupMenuDivider(
  color: Colors.deepOrange,
)
```

</callout-box>

### endIndent

[PopupMenuDivider] 结束端预留的空白量。

{@macro material_ui.Divider.endIndent}

### height

override
分隔线条目的高度。

默认为 16 像素。

### indent

[PopupMenuDivider] 起始端预留的空白量。

{@macro material_ui.Divider.indent}

### radius

[PopupMenuDivider] 边框的圆角半径。

{@macro material_ui.Divider.radius}

### thickness

[PopupMenuDivider] 中所绘制线条的粗细。

{@macro material_ui.Divider.thickness}
