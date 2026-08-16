---
title: ClipContext
slug: ClipContext-class
---

[PaintingContext] 使用的裁剪工具类。

## 实例属性

### canvas

无 setter
用于绘制的画布。

## 实例方法

### clipPathAndPaint

```dart
void clipPathAndPaint(
  Path path,
  Clip clipBehavior,
  Rect bounds,
  VoidCallback painter,
)
```

根据 [Clip] 用 [Path] 裁剪 [canvas]，然后进行绘制。绘制完成后，[canvas] 会恢复到裁剪前的状态。

`bounds` 是用于 [Clip.antiAliasWithSaveLayer] 的 saveLayer 边界。

### clipRRectAndPaint

```dart
void clipRRectAndPaint(
  RRect rrect,
  Clip clipBehavior,
  Rect bounds,
  VoidCallback painter,
)
```

根据 `rrect` 用 [Path] 裁剪 [canvas]，然后进行绘制。绘制完成后，[canvas] 会恢复到裁剪前的状态。

`bounds` 是用于 [Clip.antiAliasWithSaveLayer] 的 saveLayer 边界。

### clipRSuperellipseAndPaint

```dart
void clipRSuperellipseAndPaint(
  RSuperellipse rse,
  Clip clipBehavior,
  Rect bounds,
  VoidCallback painter,
)
```

根据给定的圆角超椭圆（rounded superellipse）用 [Path] 裁剪 [canvas]，然后进行绘制。绘制完成后，[canvas] 会恢复到裁剪前的状态。

`bounds` 是用于 [Clip.antiAliasWithSaveLayer] 的 saveLayer 边界。

### clipRectAndPaint

```dart
void clipRectAndPaint(
  Rect rect,
  Clip clipBehavior,
  Rect bounds,
  VoidCallback painter,
)
```

根据 `rect` 用 [Path] 裁剪 [canvas]，然后进行绘制。绘制完成后，[canvas] 会恢复到裁剪前的状态。

`bounds` 是用于 [Clip.antiAliasWithSaveLayer] 的 saveLayer 边界。
