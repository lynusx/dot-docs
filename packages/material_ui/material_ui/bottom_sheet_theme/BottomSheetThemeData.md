---
title: BottomSheetThemeData
slug: BottomSheetThemeData-class
---

定义 [BottomSheet] 的 [Material] 的默认属性值。

后代组件通过 `Theme.of(context).bottomSheetTheme` 获取当前的 [BottomSheetThemeData] 对象。可以使用 [BottomSheetThemeData.copyWith] 自定义 [BottomSheetThemeData] 实例。

通常，[BottomSheetThemeData] 是通过 [ThemeData.bottomSheetTheme] 作为整体 [Theme] 的一部分来指定的。

[BottomSheetThemeData] 的所有属性默认均为 `null`。为 null 时，[BottomSheet] 会提供自己的默认值。

另请参阅：

- [ThemeData]，用于描述应用程序的整体主题信息。

## 构造函数

### new

```dart
const BottomSheetThemeData({
  Color? backgroundColor,
  Color? surfaceTintColor,
  double? elevation,
  Color? modalBackgroundColor,
  Color? modalBarrierColor,
  Color? shadowColor,
  double? modalElevation,
  ShapeBorder? shape,
  bool? showDragHandle,
  Color? dragHandleColor,
  Size? dragHandleSize,
  Clip? clipBehavior,
  BoxConstraints? constraints,
})
```

创建一个可用于 [ThemeData.bottomSheetTheme] 的主题。

## 静态方法

### lerp

```dart
BottomSheetThemeData? lerp(
  BottomSheetThemeData? a,
  BottomSheetThemeData? b,
  double t,
)
```

在两个底部工作表（bottom sheet）主题之间进行线性插值。

如果两个参数均为 null，则返回 null。

{@macro dart.ui.shadow.lerp}

## 实例属性

### backgroundColor

覆盖 [BottomSheet.backgroundColor] 的默认值。

如果为 null，[BottomSheet] 默认使用 [Material] 的默认值。

### clipBehavior

覆盖 [BottomSheet.clipBehavior] 的默认值。

如果为 null，[BottomSheet] 使用 [Clip.none]。

### constraints

约束 [BottomSheet] 的尺寸。

如果为 null，该底部工作表的尺寸将不受约束。

### dragHandleColor

覆盖 [BottomSheet.dragHandleColor] 的默认值。

### dragHandleSize

覆盖 [BottomSheet.dragHandleSize] 的默认值。

### elevation

覆盖 [BottomSheet.elevation] 的默认值。

{@macro material_ui.material.elevation}

如果为 null，[BottomSheet] 默认使用 0.0。

### modalBackgroundColor

当该底部工作表以模态底部工作表形式呈现时，[BottomSheet.backgroundColor] 使用的值。

### modalBarrierColor

当该底部工作表以模态底部工作表形式呈现时，覆盖遮罩层颜色的默认值。

### modalElevation

当该底部工作表以模态底部工作表形式呈现时，[BottomSheet.elevation] 使用的值。

### shadowColor

覆盖 [BottomSheet.shadowColor] 的默认值。

### shape

覆盖 [BottomSheet.shape] 的默认值。

如果为 null，则不为 [BottomSheet] 指定覆盖形状，因此该 [BottomSheet] 为矩形。

### showDragHandle

覆盖 [BottomSheet.showDragHandle] 的默认值。

### surfaceTintColor

覆盖 surfaceTintColor 的默认值。

如果为 null，[BottomSheet] 不会显示叠加颜色。

更多详情请参阅 [Material.surfaceTintColor]。

## 实例方法

### copyWith

```dart
BottomSheetThemeData copyWith({
  Color? backgroundColor,
  Color? surfaceTintColor,
  double? elevation,
  Color? modalBackgroundColor,
  Color? modalBarrierColor,
  Color? shadowColor,
  double? modalElevation,
  ShapeBorder? shape,
  bool? showDragHandle,
  Color? dragHandleColor,
  Size? dragHandleSize,
  Clip? clipBehavior,
  BoxConstraints? constraints,
})
```

创建此对象的一个副本，并将给定字段替换为新值。
</content>
