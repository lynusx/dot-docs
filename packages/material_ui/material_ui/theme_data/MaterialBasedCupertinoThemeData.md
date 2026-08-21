---
title: MaterialBasedCupertinoThemeData
slug: MaterialBasedCupertinoThemeData-class
---

一个 [CupertinoThemeData]，会将未指定的主题属性交由上游的 Material [ThemeData] 决定。

Material [Theme] 使用这种类型的 [CupertinoThemeData]，让 [CupertinoTheme] 与 Material 主题的颜色和文本样式保持协调一致。

在最基本的情况下，[ThemeData] 的 `cupertinoOverrideTheme` 为 null，此时后代 Cupertino 组件的样式均派生自 Material 主题。

若要覆盖由 Material 派生的 Cupertino 样式中的某些部分，可以使用 `cupertinoOverrideTheme` 的构造参数。

若要让 Cupertino 样式完全脱离 Material 主题的派生关系，可以在 Material [Theme] 的后代中插入另一个 [CupertinoTheme] 组件。对于 [MaterialApp]，可以通过其构造函数的 `builder` 参数来实现。

另请参阅：

- [CupertinoThemeData]，其构造参数为 null 时，默认使用合理的 iOS 样式默认值，而不是与 Material 主题保持协调。
- [Theme]，插入带有此 [MaterialBasedCupertinoThemeData] 的 [CupertinoTheme] 的组件。

## 构造函数

### new

```dart
MaterialBasedCupertinoThemeData({required ThemeData materialTheme})
```

基于一个 Material [ThemeData] 及其 `cupertinoOverrideTheme` 创建一个 [MaterialBasedCupertinoThemeData]。

## 实例方法

### copyWith

```dart
MaterialBasedCupertinoThemeData copyWith({
  Brightness? brightness,
  Color? primaryColor,
  Color? primaryContrastingColor,
  CupertinoTextThemeData? textTheme,
  Color? barBackgroundColor,
  Color? scaffoldBackgroundColor,
  Color? selectionHandleColor,
  bool? applyThemeToAll,
})
```

override
复制 [ThemeData] 的 `cupertinoOverrideTheme`。

返回的 [CupertinoThemeData] 中只包含 [ThemeData] 的 `cupertinoOverrideTheme` 中已指定的覆盖属性，以及新指定的参数。不会复制任何来自 iOS 默认值或来自级联 Material 主题属性的派生属性。

此 [copyWith] 无法更改底层的 Material [ThemeData]。要更改底层的 Material [ThemeData]，请创建一个新的 Material [Theme]，并在该 Material [ThemeData] 上使用 [ThemeData.copyWith]。
