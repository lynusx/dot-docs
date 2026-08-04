---
title: SizedBox
slug: SizedBox-class
---

A box with a specified size.

{@youtube 560 315 https://www.youtube.com/watch?v=EHPu_DzRfqA}

If given a child, this widget will try to size its child as close to the specified [height] and [width] as possible given the parent's constraints. If either the width or height is null, this widget will try to size itself to match the child's size in that dimension. If the child's size depends on the size of its parent, the height and width must be provided.

If not given a child, [SizedBox] will try to size itself as close to the specified height and width as possible given the parent's constraints. If [height] or [width] is null or unspecified, it will be treated as zero.

The [SizedBox.expand] constructor can be used to make a [SizedBox] that sizes itself to fit the parent. It is equivalent to setting [width] and [height] to [double.infinity].

{@tool snippet}

This snippet makes the child widget (a [Card] with some [Text]) have the exact size 200x300, parental constraints permitting:

```dart
const SizedBox(
  width: 200.0,
  height: 300.0,
  child: Card(child: Text('Hello World!')),
)
```
{@end-tool}

## Troubleshooting

### Why is my [SizedBox] ignored?

In Flutter's layout protocol constraints go down, and sizes go up. A widget must respect the constraints passed by its parent. This can cause a [SizedBox]'s values to be ignored:

{@tool snippet}

This snippet makes the [ColoredBox] size 200x200. The 100x100 size is ignored because it is incompatible with its parent constraints of exactly 200x200:

```dart
const SizedBox(
  width: 200.0,
  height: 200.0,
  child: SizedBox( // Ignored!
    width: 100.0,
    height: 100.0,
    child: ColoredBox(color: Colors.green),
  ),
)
```
{@end-tool}

This can be fixed by wrapping the child [SizedBox] in a widget that lets it be any size up to the size of the parent, such as [Center] or [Align].

See also:

- [ConstrainedBox], a more generic version of this class that takes arbitrary [BoxConstraints] instead of an explicit width and height.
- [UnconstrainedBox], a container that tries to let its child draw without constraints.
- [FractionallySizedBox], a widget that sizes its child to a fraction of the total available space.
- [AspectRatio], a widget that attempts to fit within the parent's constraints while also sizing its child to match a given aspect ratio.
- [FittedBox], which sizes and positions its child widget to fit the parent according to a given [BoxFit] discipline.
- The [catalog of layout widgets](https://flutter.dev/widgets/layout/).
- [Understanding constraints](https://docs.flutter.dev/ui/layout/constraints), an in-depth article about layout in Flutter.

## 构造函数

### new

```dart
const SizedBox({Key? key, double? width, double? height, Widget? child})
```

Creates a fixed size box. The [width] and [height] parameters can be null to indicate that the size of the box should not be constrained in the corresponding dimension.

### expand

```dart
const SizedBox.expand({Key? key, Widget? child})
```

Creates a box that will become as large as its parent allows.

### fromSize

```dart
SizedBox.fromSize({Key? key, Widget? child, Size? size})
```

Creates a box with the specified size.

### shrink

```dart
const SizedBox.shrink({Key? key, Widget? child})
```

Creates a box that will become as small as its parent allows.

### square

```dart
const SizedBox.square({Key? key, Widget? child, double? dimension})
```

Creates a box whose [width] and [height] are equal.

## 实例属性

### height
If non-null, requires the child to have exactly this height.

### width
If non-null, requires the child to have exactly this width.

