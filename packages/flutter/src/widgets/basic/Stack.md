---
title: Stack
slug: Stack-class
---

一个根据其自身盒子边缘来定位子组件的组件。

如果你想以简单的方式让多个子组件重叠显示，这个类会很有用，例如让一些文字和一张图片叠加显示，上面再叠加一个渐变和一个贴在底部的按钮。

{@youtube 560 315 https://www.youtube.com/watch?v=liEGSeD3Zt8}

[Stack] 组件的每个子组件要么是_已定位（positioned）_，要么是_未定位（non-positioned）_。已定位的子组件是指那些被包裹在 [Positioned] 组件中、且该 Positioned 组件至少有一个非空属性的子组件。Stack 会调整自身尺寸以容纳所有未定位的子组件，这些未定位子组件会根据 [alignment]（在从左到右的环境中默认为左上角，在从右到左的环境中默认为右上角）进行定位。已定位的子组件随后会根据它们的 top、right、bottom 和 left 属性，相对于 stack 进行放置。

Stack 会按顺序绘制其子组件，第一个子组件位于最底层。如果你想改变子组件的绘制顺序，可以按新的顺序重建 stack。如果以这种方式重新排序子组件，建议为子组件指定非空的 key。这些 key 会让框架将子组件对应的底层对象移动到新的位置，而不是在新位置重新创建它们。

关于 stack 布局算法的更多细节，请参阅 [RenderStack]。

如果你想按特定模式排布多个子组件，或者想制作自定义布局管理器，你可能更需要使用 [CustomMultiChildLayout]。需要特别注意的是，使用 [Stack] 时，你无法根据子组件自身的尺寸或 stack 自身的尺寸来定位子组件。

{@tool snippet}

使用 [Stack]，你可以将多个组件相互叠加定位。

![The sample creates a blue box that overlaps a larger green box, which itself overlaps an even larger red box.](https://flutter.github.io/assets-for-api-docs/assets/widgets/stack.png)

```dart
Stack(
  children: <Widget>[
    Container(
      width: 100,
      height: 100,
      color: Colors.red,
    ),
    Container(
      width: 90,
      height: 90,
      color: Colors.green,
    ),
    Container(
      width: 80,
      height: 80,
      color: Colors.blue,
    ),
  ],
)
```

{@end-tool}

{@tool snippet}

这个示例展示了如何使用 [Stack] 添加渐变背景来增强文字的可见性。

![The gradient fades from transparent to dark grey at the bottom, with white text on top of the darker portion.](https://flutter.github.io/assets-for-api-docs/assets/widgets/stack_with_gradient.png)

```dart
SizedBox(
  width: 250,
  height: 250,
  child: Stack(
    children: <Widget>[
      Container(
        width: 250,
        height: 250,
        color: Colors.white,
      ),
      Container(
        padding: const EdgeInsets.all(5.0),
        alignment: Alignment.bottomCenter,
        decoration: BoxDecoration(
          gradient: LinearGradient(
            begin: Alignment.topCenter,
            end: Alignment.bottomCenter,
            colors: <Color>[
              Colors.black.withAlpha(0),
              Colors.black12,
              Colors.black45
            ],
          ),
        ),
        child: const Text(
          'Foreground Text',
          style: TextStyle(color: Colors.white, fontSize: 20.0),
        ),
      ),
    ],
  ),
)
```

{@end-tool}

另请参阅：

- [Align]，根据子组件的尺寸来调整自身尺寸，并根据 [Alignment] 值定位子组件。
- [CustomSingleChildLayout]，使用一个委托来控制单个子组件的布局。
- [CustomMultiChildLayout]，使用一个委托来定位多个子组件。
- [Flow]，使用变换矩阵在绘制阶段控制其子组件。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const Stack({
  Key? key,
  AlignmentGeometry alignment = AlignmentDirectional.topStart,
  TextDirection? textDirection,
  StackFit fit = StackFit.loose,
  Clip clipBehavior = Clip.hardEdge,
  List<Widget> children,
})
```

创建一个 stack 布局组件。

默认情况下，stack 中未定位的子组件按其左上角对齐。

## 实例属性

### alignment

如何在 stack 中对齐未定位和部分定位的子组件。

未定位的子组件相互之间的放置方式，会使由 [alignment] 决定的那些点重合在一起。例如，如果 [alignment] 是 [Alignment.topLeft]，那么每个未定位子组件的左上角都会位于同一全局坐标处。

部分定位的子组件——即那些没有在某个特定轴上指定对齐方式的子组件（例如既没设置 `top` 也没设置 `bottom`）——会使用 alignment 来决定它们在该未充分指定的轴上应如何定位。

默认为 [AlignmentDirectional.topStart]。

另请参阅：

- [Alignment]，一个提供便捷常量的类，通常用于指定 [AlignmentGeometry]。
- [AlignmentDirectional]，与 [Alignment] 类似，但用于指定相对文本方向的对齐方式。

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

Stack 只会裁剪那些_几何形状（geometry）_溢出 stack 的子组件。一个在其自身边界之外进行绘制的子组件（例如带阴影的盒子）不会被裁剪，无论此属性的值是什么。同样，如果某个子组件自身的后代溢出了 stack，该子组件也不会被裁剪，因为只有 stack 的直接子组件的几何形状会被纳入考量。[Transform] 就是一个能让其子组件在自身几何形状之外进行绘制的组件示例。

要裁剪那些几何形状没有溢出 stack 的子组件，可以考虑使用 [ClipRect] 组件。

即使将此属性设为 [Clip.none]，stack 自身也不会扩展其命中测试（hit-test）区域：落在 stack 自身边界之外的指针事件不会到达任何子组件，即使该子组件在该区域内被绘制。

默认为 [Clip.hardEdge]。

### fit

如何在 stack 中确定未定位子组件的尺寸。

从父组件传给 [Stack] 的约束，要么被放松（[StackFit.loose]），要么被收紧为其最大尺寸（[StackFit.expand]）。

### textDirection

用于解析 [alignment] 的文本方向。

默认为周边环境中的 [Directionality]。
