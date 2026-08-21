---
title: SegmentedButtonTheme
slug: SegmentedButtonTheme-class
---

一个继承组件，为该组件子树中的 [SegmentedButton] 定义视觉属性。

此处指定的值会用于 [SegmentedButton] 那些没有被显式赋予非空值的属性。

## 构造函数

### new

```dart
const SegmentedButtonTheme({
  super.key,
  required SegmentedButtonThemeData data,
  required super.child,
})
```

创建一个 [SegmentedButtonTheme]，用于控制后代 [SegmentedButton] 的视觉参数。

## 静态方法

### maybeOf

```dart
SegmentedButtonThemeData? maybeOf(BuildContext context)
```

包含给定 context 的、此类最近的实例中的数据（如果存在）。

如果希望允许没有 [SegmentedButtonTheme] 处于作用域内的情况，可以使用此函数。如果期望 [SegmentedButtonThemeData] 非空，则更适合使用 [SegmentedButtonTheme.of]。

如果作用域内没有 [SegmentedButtonTheme]，此函数将返回 null。

典型用法如下：

```dart
SegmentedButtonThemeData? theme = SegmentedButtonTheme.maybeOf(context);
if (theme == null) {
  // 改为执行其他操作。
}
```

另请参阅：

- [of]，如果找不到 [SegmentedButtonTheme] 祖先节点，会返回 [ThemeData.segmentedButtonTheme] 而不是返回 null。

### of

```dart
SegmentedButtonThemeData of(BuildContext context)
```

包含给定 context 的、此类最近的实例中的 [data]。

如果作用域内没有 [SegmentedButtonTheme]，此函数会返回环境 [Theme] 中的 [ThemeData.segmentedButtonTheme]。

典型用法如下：

```dart
SegmentedButtonThemeData theme = SegmentedButtonTheme.of(context);
```

另请参阅：

- [maybeOf]，如果找不到 [SegmentedButtonTheme] 祖先节点，会返回 null。

## 实例属性

### data

指定后代 [SegmentedButton] 组件所使用的视觉属性。
