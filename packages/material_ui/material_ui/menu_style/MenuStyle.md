---
title: MenuStyle
slug: MenuStyle-class
---

菜单共有的可视属性。

由 [MenuBar] 和 [MenuAnchor] 创建的菜单及其主题都拥有一个 [MenuStyle] 属性，用于定义要覆盖默认值的可视属性。默认值由各个菜单组件自身定义，通常基于整体主题的 [ThemeData.colorScheme] 和 [ThemeData.textTheme]。

[MenuStyle] 的所有属性默认均为 null。

[MenuStyle] 的许多属性都是 [WidgetStateProperty] 对象，会根据菜单的状态解析为不同的值。例如，[Color] 类型属性使用 `WidgetStateProperty<Color>` 定义，可根据菜单是否处于按下、悬停、聚焦、禁用等状态解析出不同的颜色。

这些属性既可以只覆盖某一个状态的默认值，也可以覆盖所有状态。例如，要创建一个 [SubmenuButton]，使其仅在菜单被按下时，背景色为配色方案主色的 50% 不透明度版本，可以这样写：

```dart
SubmenuButton(
  menuStyle: MenuStyle(
    backgroundColor: WidgetStateProperty.resolveWith<Color?>(
      (Set<WidgetState> states) {
        if (states.contains(WidgetState.focused)) {
          return Theme.of(context).colorScheme.primary.withValues(alpha: 0.5);
        }
        return null; // Use the component's default.
      },
    ),
  ),
  menuChildren: const <Widget>[ /* ... */ ],
  child: const Text('Fly me to the moon'),
),
```

在这种情况下，菜单其他状态的背景色都会回退到 [SubmenuButton] 的默认值。要为所有状态无条件设置菜单的 [backgroundColor]，可以这样写：

```dart
const SubmenuButton(
  menuStyle: MenuStyle(
    backgroundColor: WidgetStatePropertyAll<Color>(Colors.green),
  ),
  menuChildren: <Widget>[ /* ... */ ],
  child: Text('Let me play among the stars'),
),
```

要以相同方式配置应用中的所有菜单，可指定整体主题的 `menuTheme`：

```dart
MaterialApp(
  theme: ThemeData(
    menuTheme: const MenuThemeData(
      style: MenuStyle(backgroundColor: WidgetStatePropertyAll<Color>(Colors.red)),
    ),
  ),
  home: const MyAppHome(),
),
```

另请参阅：

- [MenuAnchor]，用于承载级联菜单的组件。
- [MenuBar]，用于定义承载级联菜单的按钮菜单栏的组件。
- [MenuButtonTheme]，[SubmenuButton] 和 [MenuItemButton] 的主题。
- [ButtonStyle]，用于按钮样式的类似配置对象。

## 构造函数

### new

```dart
const MenuStyle({
  WidgetStateProperty<Color?>? backgroundColor,
  WidgetStateProperty<Color?>? shadowColor,
  WidgetStateProperty<Color?>? surfaceTintColor,
  WidgetStateProperty<double?>? elevation,
  WidgetStateProperty<EdgeInsetsGeometry?>? padding,
  WidgetStateProperty<Size?>? minimumSize,
  WidgetStateProperty<Size?>? fixedSize,
  WidgetStateProperty<Size?>? maximumSize,
  WidgetStateProperty<BorderSide?>? side,
  WidgetStateProperty<OutlinedBorder?>? shape,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  VisualDensity? visualDensity,
  AlignmentGeometry? alignment,
})
```

创建一个 [MenuStyle]。

## 静态方法

### lerp

```dart
MenuStyle? lerp(MenuStyle? a, MenuStyle? b, double t)
```

在两个 [MenuStyle] 之间进行线性插值。

## 实例属性

### alignment

确定子菜单打开时相对于触发它的按钮的期望对齐方式。

如果没有足够的空间以给定的对齐方式打开菜单，而按钮的另一侧有空间，则对齐方式会切换为相反方向（1 变为 -1，以此类推），菜单会尝试出现在按钮的另一侧。如果那一侧空间同样不足，菜单会被尽可能地推移，以显示出自身尽可能多的内容，此时可能会与父按钮重叠。

### backgroundColor

菜单的背景填充色。

### elevation

菜单所在 [Material] 的阴影高度（elevation）。

### fixedSize

菜单的尺寸。

此尺寸仍受样式的 [minimumSize] 和 [maximumSize] 约束。值为 [double.infinity] 的固定尺寸维度会被忽略。

要指定固定宽度和默认高度的菜单，可使用 `fixedSize: Size.fromWidth(320)`。同样，要指定固定高度和默认宽度，可使用 `fixedSize: Size.fromHeight(100)`。

### maximumSize

菜单自身的最大尺寸。

此属性为 [Size.infinite] 或 null 时，表示菜单的最大尺寸不受约束。

此值必须大于或等于 [minimumSize]。

### minimumSize

菜单自身的最小尺寸。

此值必须小于或等于 [maximumSize]。

### mouseCursor

鼠标指针进入或悬停在该菜单的 [InkWell] 上时所显示的光标。

### padding

菜单边界与其子组件之间的内边距。

### shadowColor

菜单所在 [Material] 的阴影颜色。

在深色主题下，Material 的阴影高度投影可能难以看清，因此菜单类默认会添加一层半透明叠加层来表示阴影高度。参阅 [ThemeData.applyElevationOverlayColor]。

### shape

菜单底层 [Material] 的形状。

此形状会与 [side] 结合，创建一个带轮廓装饰的形状。

### side

菜单轮廓的颜色和粗细。

此值会与 [shape] 结合，创建一个带轮廓装饰的形状。

### surfaceTintColor

菜单所在 [Material] 的表面色调颜色。

更多详情请参阅 [Material.surfaceTintColor]。

### visualDensity

定义菜单布局的紧凑程度。

{@macro material_ui.themedata.visualDensity}

另请参阅：

- [ThemeData.visualDensity]，用于为 [Theme] 内的所有组件指定 [visualDensity]。

## 实例方法

### copyWith

```dart
MenuStyle copyWith({
  WidgetStateProperty<Color?>? backgroundColor,
  WidgetStateProperty<Color?>? shadowColor,
  WidgetStateProperty<Color?>? surfaceTintColor,
  WidgetStateProperty<double?>? elevation,
  WidgetStateProperty<EdgeInsetsGeometry?>? padding,
  WidgetStateProperty<Size?>? minimumSize,
  WidgetStateProperty<Size?>? fixedSize,
  WidgetStateProperty<Size?>? maximumSize,
  WidgetStateProperty<BorderSide?>? side,
  WidgetStateProperty<OutlinedBorder?>? shape,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  VisualDensity? visualDensity,
  AlignmentGeometry? alignment,
})
```

返回此 MenuStyle 的一个副本，其中给定字段已替换为新值。

### merge

```dart
MenuStyle merge(MenuStyle? style)
```

返回此 MenuStyle 的一个副本，其中 [style] 中的非空字段已替换此 MenuStyle 中对应的空字段。

换句话说，[style] 用于填充此 MenuStyle 中未指定（null）的字段。
