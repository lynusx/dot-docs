---
title: DropdownMenuTheme
slug: DropdownMenuTheme-class
---

一个继承组件（InheritedWidget），用于为该组件子树中的 [DropdownMenu] 定义视觉属性。

此处指定的值将用于 [DropdownMenu] 中未被显式赋予非空值的属性。

## 构造函数

### new

```dart
const DropdownMenuTheme({
  super.key,
  required DropdownMenuThemeData data,
  required super.child,
})
```

创建一个 [DropdownMenuTheme]，用于控制后代 [DropdownMenu] 的视觉参数。

## 静态方法

### maybeOf

```dart
DropdownMenuThemeData? maybeOf(BuildContext context)
```

返回距离给定 context 最近的此类实例中的数据（如果存在）。

如果希望允许作用域内不存在 [DropdownMenuTheme] 的情况，请使用此函数。在期望 [DropdownMenuThemeData] 非空的场景下，应优先使用 [DropdownMenuTheme.of]。

如果作用域内没有 [DropdownMenuTheme]，此函数将返回 null。

典型用法如下：

```dart
DropdownMenuThemeData? theme = DropdownMenuTheme.maybeOf(context);
if (theme == null) {
  // 改为执行其他操作。
}
```

另请参阅：

- [of]，如果找不到 [DropdownMenuTheme] 祖先节点，它会返回 [ThemeData.dropdownMenuTheme]，而不是返回 null。

### of

```dart
DropdownMenuThemeData of(BuildContext context)
```

从距离最近的祖先 [DropdownMenuTheme] 中获取 [DropdownMenuThemeData]。

如果没有外围的 [DropdownMenuTheme] 组件，则使用 [ThemeData.dropdownMenuTheme]。

典型用法如下：

```dart
DropdownMenuThemeData theme = DropdownMenuTheme.of(context);
```

另请参阅：

- [maybeOf]，如果找不到 [DropdownMenuTheme] 祖先节点，它会返回 null。

## 实例属性

### data

指定后代 [DropdownMenu] 组件所使用的视觉属性。
