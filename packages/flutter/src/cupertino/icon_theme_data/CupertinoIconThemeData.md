---
title: CupertinoIconThemeData
slug: CupertinoIconThemeData-class
---

An [IconThemeData] subclass that automatically resolves its [color] when retrieved using [IconTheme.of].

## 构造函数

### new

```dart
const CupertinoIconThemeData({
  double? size,
  double? fill,
  double? weight,
  double? grade,
  double? opticalSize,
  Color? color,
  double? opacity,
  List<Shadow>? shadows,
  bool? applyTextScaling,
})
```

Creates a [CupertinoIconThemeData].

## 实例方法

### copyWith

```dart
CupertinoIconThemeData copyWith({
  double? size,
  double? fill,
  double? weight,
  double? grade,
  double? opticalSize,
  Color? color,
  double? opacity,
  List<Shadow>? shadows,
  bool? applyTextScaling,
})
```

override
Creates a copy of this icon theme but with the given fields replaced with the new values.

### resolve

```dart
IconThemeData resolve(BuildContext context)
```

override
Called by [IconTheme.of] to resolve [color] against the given [BuildContext].

