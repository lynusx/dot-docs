---
title: DebugOverflowIndicatorMixin
slug: DebugOverflowIndicatorMixin-mixin
---

当 [RenderObject] 溢出其容器时绘制的一种混入指示器。

某些作为容器的 RenderObject 会使用它来显示其子级在何处、以多大程度溢出了容器。这些指示器通常只在调试构建中显示（对 [paintOverflowIndicator] 的调用被包裹在断言中）。

当容器溢出时，此类还会向控制台打印一条调试消息。它会在首次发生溢出时打印，此后每次调用 [reassemble] 后也会打印一次。

{@tool snippet}

```dart
class MyRenderObject extends RenderAligningShiftedBox with DebugOverflowIndicatorMixin {
  MyRenderObject({
    super.alignment = Alignment.center,
    required super.textDirection,
    super.child,
  });

  late Rect _containerRect;
  late Rect _childRect;

  @override
  void performLayout() {
    // ...
    final BoxParentData childParentData = child!.parentData! as BoxParentData;
    _containerRect = Offset.zero & size;
    _childRect = childParentData.offset & child!.size;
  }

  @override
  void paint(PaintingContext context, Offset offset) {
    // Do normal painting here...
    // ...

    assert(() {
      paintOverflowIndicator(context, offset, _containerRect, _childRect);
      return true;
    }());
  }
}
```

{@end-tool}

另请参阅：

- [RenderConstraintsTransformBox] 和 [RenderFlex]，均为使用此指示器混入的类的示例。

## 实例方法

### paintOverflowIndicator

```dart
void paintOverflowIndicator(
  PaintingContext context,
  Offset offset,
  Rect containerRect,
  Rect childRect, {
  List<DiagnosticsNode>? overflowHints,
})
```

应在需要绘制溢出指示器时调用。

通常只在发生溢出时调用，且仅在调试构建中调用。

示例代码请参阅 [DebugOverflowIndicatorMixin] 文档。
</content>
