---
title: MagnifierController
slug: MagnifierController-class
---

放大镜的控制器。

相比直接持有一个原始的 [OverlayEntry]，[MagnifierController] 的主要优势在于它会处理放大镜播放入场/出场动画时的等待逻辑。

如果放大镜需要有入场/出场动画，应将该动画控制器提供给 [MagnifierController.animationController]。此后 [MagnifierController] 会驱动这个 [AnimationController]，并在其动画播放完成后再将其从 [Overlay] 中移除。

要检查放大镜的状态，参见 [MagnifierController.shown]。

## 构造函数

### new

```dart
MagnifierController({AnimationController? animationController})
```

如果放大镜没有入场/出场动画，[animationController] 应保持为 null。

## 静态方法

### shiftWithinBounds

```dart
Rect shiftWithinBounds({required Rect rect, required Rect bounds})
```

一个用于根据 [rect] 计算出一个新 [Rect] 的工具方法，该新矩形会被完全约束在 [bounds] 之内。

输出矩形中的任意一点都保证同时也是 [bounds] 内的一个点。

如果 [rect] 的宽度大于 [bounds] 的宽度，或者 [rect] 的高度大于 [bounds] 的高度，则会导致运行时错误。

该算法会以最短的移动距离平移 [rect]，使其完全位于 [bounds] 之内。

如果 [rect] 本就在 [bounds] 之内，则不会对 [rect] 做任何移动，[rect] 会被原样返回。

输出矩形的某个点恰好落在 [bounds] 的边缘上是完全合法的。如果期望输出矩形的所有边都不与 [bounds] 的边平行，可以参考对 [bounds] 使用 [Rect.deflate] 收缩 1 来实现这种效果。

## 实例属性

### animationController

分别在触发显示/隐藏时会被驱动播放入场/出场动画的控制器。

### overlayEntry

无 setter
放大镜的 [OverlayEntry]（如果当前处于 overlay 中）。

之所以公开这个属性，是为了让其他 overlay entry 可以被放置在这个 [overlayEntry] 的上方或下方。在该 [OverlayEntry] 中，绘制顺序位于 [RawMagnifier] 之后的任何内容都不会显示在放大镜里；如果希望某个 overlay entry 显示在放大镜中，就 _必须_ 将其放置在放大镜的下方。

{@tool snippet}

```dart
void magnifierShowExample(BuildContext context) {
  final MagnifierController myMagnifierController = MagnifierController();

  // Placed below the magnifier, so it will show.
  Overlay.of(context).insert(OverlayEntry(
      builder: (BuildContext context) => const Text('I WILL display in the magnifier')));

  // Will display in the magnifier, since this entry was passed to show.
  final OverlayEntry displayInMagnifier = OverlayEntry(
      builder: (BuildContext context) =>
          const Text('I WILL display in the magnifier'));

  Overlay.of(context)
      .insert(displayInMagnifier);
  myMagnifierController.show(
      context: context,
      below: displayInMagnifier,
      builder: (BuildContext context) => const RawMagnifier(
            size: Size(100, 100),
          ));

  // By default, new entries will be placed over the top entry.
  Overlay.of(context).insert(OverlayEntry(
      builder: (BuildContext context) => const Text('I WILL NOT display in the magnifier')));

  Overlay.of(context).insert(
      below:
          myMagnifierController.overlayEntry, // Explicitly placed below the magnifier.
      OverlayEntry(
          builder: (BuildContext context) => const Text('I WILL display in the magnifier')));
}
```

{@end-tool}

要检查放大镜是否处于 overlay 中，请使用 [shown]。即使放大镜不可见，[overlayEntry] 字段也可能不为 null。

### shown

无 setter
放大镜当前是否正在显示。

当 overlay 中没有任何内容，或 [animationController] 处于 [AnimationStatus.dismissed] 状态，又或 [animationController] 正在播放出场动画（即处于 [AnimationStatus.reverse] 状态）时，该值为 false。

反之则为 true，即 overlay 不为空，且 [animationController] 要么为 null，要么处于 [AnimationStatus.completed] 状态，或处于 [AnimationStatus.forward] 状态。

## 实例方法

### hide

```dart
Future<void> hide({bool removeFromOverlay = true})
```

安排隐藏放大镜。

如果该 [MagnifierController] 有一个 [AnimationController]，则 [hide] 会反向播放该动画控制器并等待动画完成。之后，如果 [removeFromOverlay] 为 true，则将放大镜从 overlay 中移除。

一般情况下 `removeFromOverlay` 应为 true，除非该放大镜需要在多次显示/隐藏之间保留状态。

另请参阅：

- [removeFromOverlay]：会同步地将 [OverlayEntry] 从 [Overlay] 中移除。

### removeFromOverlay

```dart
void removeFromOverlay()
```

将 [OverlayEntry] 从 [Overlay] 中移除。

无论出场动画如何，该方法都会同步移除 [OverlayEntry]：这会导致带有动画的 [OverlayEntry] 被突兀地移除。

若要让 [OverlayEntry] 播放完其出场动画，可以改为调用 [hide]，并将 `removeFromOverlay` 设为 true，还可以选择等待其返回的 Future。

### show

```dart
Future<void> show({
  required BuildContext context,
  required WidgetBuilder builder,
  Widget? debugRequiredFor,
  OverlayEntry? below,
})
```

显示放大镜。

返回一个 Future，会在放大镜完全显示（即入场动画播放完成）后完成。

要控制哪些 overlay 会在放大镜中显示，请使用 `below`。关于如何使用 `below`，更多细节参见 [overlayEntry]。

如果放大镜已经存在（即 [overlayEntry] != null），[show] 会直接替换旧的 overlay，而不会播放出场动画。可以考虑先 await [hide]，以实现从旧放大镜到新放大镜的动画过渡。
