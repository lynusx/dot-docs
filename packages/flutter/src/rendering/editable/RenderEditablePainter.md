---
title: RenderEditablePainter
slug: RenderEditablePainter-class
---

一个接口，用于在 [RenderEditable] 的边界内、其文本内容的上方或下方进行绘制。

该绘制器通常用于绘制依赖于文本布局度量的辅助内容（例如绘制光标和文本高亮块）。它可以独立于所属的 [RenderEditable] 进行绘制，从而在只有辅助内容发生变化（例如光标闪烁）时重绘，而不会触发整个 [RenderEditable] 栈的重绘。以下情况会安排其重绘：

- 它被指定给一个新的 [RenderEditable]（替换了之前的 [RenderEditablePainter]），且 [shouldRepaint] 方法返回 true。
- 它所依附的任意 [RenderEditable] 发生重绘。
- 调用了 [notifyListeners] 方法，这通常发生在绘制器的属性发生变化时。

另请参阅：

- [RenderEditable.foregroundPainter]，接收一个 [RenderEditablePainter] 并将其设为 [RenderEditable] 的前景绘制器。
- [RenderEditable.painter]，接收一个 [RenderEditablePainter] 并将其设为 [RenderEditable] 的背景绘制器。
- [CustomPainter]，一个类似的类，用于在 [RenderCustomPaint] 内进行绘制。

## 实例方法

### paint

```dart
void paint(Canvas canvas, Size size, RenderEditable renderEditable)
```

在 [RenderEditable] 的边界内进行绘制。

给定的 [Canvas] 与 [RenderEditable] 使用相同的坐标空间，这可能与 [RenderEditable] 的 [TextPainter] 所使用的坐标空间不同（当文本在 [RenderEditable] 内部移动时）。

当 [RenderEditable] 的 [RenderEditable.clipBehavior] 不是 [Clip.none] 时，在 [canvas] 的原点和 [size] 参数所定义区域之外执行的绘制操作可能会被裁剪掉。

### shouldRepaint

```dart
bool shouldRepaint(RenderEditablePainter? oldDelegate)
```

判断当为 [RenderEditable] 提供一个新的 [RenderEditablePainter] 时，是否需要重绘。

如果新实例所表示的信息与旧实例不同，该方法应返回 true，否则应返回 false。当 [oldDelegate] 为 null 时，此方法应始终返回 true，除非新绘制器一开始就不绘制任何内容。

如果该方法返回 false，则 [paint] 调用可能会被优化掉。不过，只要它所附着的 [RenderEditable] 发生重绘，[paint] 方法就会被调用，即便 [shouldRepaint] 返回 false 也是如此。
