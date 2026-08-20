---
title: CupertinoTextThemeData
slug: CupertinoTextThemeData-class
---

Cupertino typography theme in a [CupertinoThemeData].

## 构造函数

### new

```dart
const CupertinoTextThemeData({
  Color primaryColor = CupertinoColors.systemBlue,
  TextStyle? textStyle,
  TextStyle? actionTextStyle,
  TextStyle? actionSmallTextStyle,
  TextStyle? tabLabelTextStyle,
  TextStyle? navTitleTextStyle,
  TextStyle? navLargeTitleTextStyle,
  TextStyle? navActionTextStyle,
  TextStyle? pickerTextStyle,
  TextStyle? dateTimePickerTextStyle,
})
```

Create a [CupertinoTextThemeData].

The [primaryColor] is used to derive TextStyle defaults of other attributes such as [navActionTextStyle] and [actionTextStyle]. It must not be null when either [navActionTextStyle] or [actionTextStyle] is null. Defaults to [CupertinoColors.systemBlue].

Other [TextStyle] parameters default to default iOS text styles when unspecified.

## 实例属性

### actionSmallTextStyle

no setter
The [TextStyle] of interactive text content such as text in a small button.

### actionTextStyle

no setter
The [TextStyle] of interactive text content such as text in a button without background.

### dateTimePickerTextStyle

no setter
The [TextStyle] of date time pickers.

### navActionTextStyle

no setter
The [TextStyle] of interactive text content in navigation bars.

### navLargeTitleTextStyle

no setter
The [TextStyle] of large titles in sliver navigation bars.

### navTitleTextStyle

no setter
The [TextStyle] of titles in standard navigation bars.

### pickerTextStyle

no setter
The [TextStyle] of pickers.

### tabLabelTextStyle

no setter
The [TextStyle] of unselected tabs.

### textStyle

no setter
The [TextStyle] of general text content for Cupertino widgets.

## 实例方法

### copyWith

```dart
CupertinoTextThemeData copyWith({
  Color? primaryColor,
  TextStyle? textStyle,
  TextStyle? actionTextStyle,
  TextStyle? actionSmallTextStyle,
  TextStyle? tabLabelTextStyle,
  TextStyle? navTitleTextStyle,
  TextStyle? navLargeTitleTextStyle,
  TextStyle? navActionTextStyle,
  TextStyle? pickerTextStyle,
  TextStyle? dateTimePickerTextStyle,
})
```

Returns a copy of the current [CupertinoTextThemeData] instance with specified overrides.

### resolveFrom

```dart
CupertinoTextThemeData resolveFrom(BuildContext context)
```

Returns a copy of the current [CupertinoTextThemeData] with all the colors resolved against the given [BuildContext].

If any of the [InheritedWidget]s required to resolve this [CupertinoTextThemeData] is not found in [context], any unresolved [CupertinoDynamicColor]s will use the default trait value ([Brightness.light] platform brightness, normal contrast, [CupertinoUserInterfaceLevelData.base] elevation level).
