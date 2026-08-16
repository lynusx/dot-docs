---
title: BackdropFilter
slug: BackdropFilter-class
---

一个对已绘制的现有内容应用滤镜、然后绘制 [child] 的组件。

滤镜会应用于其父组件或祖先组件裁剪区域内的所有区域。如果没有裁剪，滤镜会应用于整个屏幕。

滤镜的结果会通过 [blendMode] 参数与背景混合。
{@template flutter.widgets.BackdropFilter.blendMode}
[blendMode] 在所有平台上都支持的唯一取值是 [BlendMode.srcOver]，它适用于大多数场景。但当 [BackdropFilter] 的父组件使用了临时缓冲区（即保存图层，save layer），例如 [Opacity] 组件那样，这个值可能会产生出人意料的结果。在这种情况下，使用 [BlendMode.src] 可以获得更理想的效果。
{@endtemplate}

如果多个背景滤镜组件共享同一个 [BackdropKey]，Flutter 引擎可以将它们合并为一次渲染操作。背景键（backdrop key）唯一标识一个背景滤镜的输入，共享时表示滤镜只需执行一次。这可以显著降低在一个场景中使用多个背景滤镜的开销。这个键既可以通过 `backdropKey` 构造函数参数手动提供，也可以通过 `.grouped` 构造函数从 [BackdropGroup] 这个 InheritedWidget 中查找获得。

彼此重叠的背景滤镜不应使用相同的背景键，否则在重叠区域的结果可能看起来像只应用了一个滤镜。

以下代码片段演示了如何使用背景键，让每个列表项都能高效地实现模糊效果。引擎只会执行一次背景模糊，但视觉效果与多次模糊完全相同。

```dart
 Widget build(BuildContext context) {
   return BackdropGroup(
     child: ListView.builder(
       itemCount: 60,
       itemBuilder: (BuildContext context, int index) {
         return ClipRect(
           child: BackdropFilter.grouped(
             filter: ui.ImageFilter.blur(
               sigmaX: 40,
               sigmaY: 40,
             ),
             child: Container(
               color: Colors.black.withValues(alpha: 0.2),
               height: 200,
               child: const Text('Blur item'),
             ),
           ),
         );
      }
    ),
  );
}
```

{@youtube 560 315 https://www.youtube.com/watch?v=dYRs7Q1vfYI}

{@tool snippet}

如果需要将 [BackdropFilter] 精确地应用到与其子组件完全匹配的区域，可以用一个精确裁剪到该子组件的裁剪组件包裹 [BackdropFilter]。

```dart
Stack(
  fit: StackFit.expand,
  children: <Widget>[
    Text('0' * 10000),
    Center(
      child: ClipRect(  // <-- clips to the 200x200 [Container] below
        child: BackdropFilter(
          filter: ui.ImageFilter.blur(
            sigmaX: 5.0,
            sigmaY: 5.0,
          ),
          child: Container(
            alignment: Alignment.center,
            width: 200.0,
            height: 200.0,
            child: const Text('Hello World'),
          ),
        ),
      ),
    ),
  ],
)
```

{@end-tool}

这种效果的开销相对较大，尤其是当滤镜是非局部的（non-local）时，比如模糊。

如果你只是想将一个 [ImageFilter] 应用到单个组件上（而不是应用到某个组件_下方_的所有内容），请改用 [ImageFiltered]。对于这种场景，[ImageFiltered] 比 [BackdropFilter] 既更易用，开销也更小。

{@tool snippet}

本示例展示了如何将对单个兄弟组件应用 [BackdropFilter] 模糊这种常见情形，替换为使用 [ImageFiltered] 组件。这样写通常更简单，而且对于模糊这类复杂滤镜，性能会有显著提升。

下面这种实现方式的开销是不必要的高。

```dart
 Widget buildBackdrop() {
   return Stack(
     children: <Widget>[
       Positioned.fill(child: Image.asset('image.png')),
       Positioned.fill(
         child: BackdropFilter(
           filter: ui.ImageFilter.blur(sigmaX: 6, sigmaY: 6),
         ),
       ),
     ],
   );
 }
```

{@end-tool}
{@tool snippet}

不妨考虑改用以下方式，直接对子组件应用模糊。

```dart
 Widget buildFilter() {
   return ImageFiltered(
     imageFilter: ui.ImageFilter.blur(sigmaX: 6, sigmaY: 6),
     child: Image.asset('image.png'),
   );
 }
```

{@end-tool}

另请参阅：

- [ImageFiltered]，它会为其子组件应用一个 [ImageFilter]。
- [DecoratedBox]，它会在一个组件下方（或上方）绘制背景。
- [Opacity]，它会改变组件自身的不透明度。
- 关于需要对 iOS PlatformView 进行模糊处理时的细节和限制，请参阅 https://flutter.dev/go/ios-platformview-backdrop-filter-blur。

## 构造函数

### new

```dart
const BackdropFilter({
  Key? key,
  ui.ImageFilter? filter,
  ImageFilterConfig? filterConfig,
  Widget? child,
  BlendMode blendMode = BlendMode.srcOver,
  bool enabled = true,
  BackdropKey? backdropGroupKey,
})
```

创建一个背景滤镜。

[blendMode] 参数默认值为 [BlendMode.srcOver]，如果提供了该参数则不能为 null。

必须且只能提供 [filter] 或 [filterConfig] 二者之一。同时提供或都不提供都会导致断言错误。

### grouped

```dart
const BackdropFilter.grouped({
  Key? key,
  ui.ImageFilter? filter,
  ImageFilterConfig? filterConfig,
  Widget? child,
  BlendMode blendMode = BlendMode.srcOver,
  bool enabled = true,
})
```

创建一个背景滤镜，它会与最近的父级 [BackdropGroup] 分为一组。

[blendMode] 参数默认值为 [BlendMode.srcOver]，如果提供了该参数则不能为 null。

这个构造函数会自动查找最近的 [BackdropGroup]，并与兄弟节点和子节点中的 [BackdropFilter] 组件共享背景输入。

必须且只能提供 [filter] 或 [filterConfig] 二者之一。同时提供或都不提供都会导致断言错误。

## 实例属性

### backdropGroupKey

标识此滤镜将应用于哪个背景的 [BackdropKey]。

背景键的默认值为 `null`。

### blendMode

用于将经过滤镜处理的背景内容混合到背景表面上的混合模式。

{@macro flutter.widgets.BackdropFilter.blendMode}

### enabled

是否对该组件的子组件应用背景滤镜操作。

出于性能考虑，推荐将 enabled 设为 `false`，而不是创建一个"空操作"（no-op）类型的滤镜。

### filter

在绘制子组件之前，应用于已绘制的现有内容的图像滤镜。

例如，可以考虑使用 [ImageFilter.blur] 来创建背景模糊效果。

[filter] 参数与 [filterConfig]（借助 [ImageFilterConfig.new] 构造函数）等效，区别仅在于一些只有 [ImageFilterConfig] 才支持的特性（例如 [ImageFilterConfig.blur] 中的 `bounds` 参数）。

### filterConfig

应用于已绘制现有内容的图像滤镜的配置。

例如，可以考虑使用 [ImageFilterConfig.blur] 来创建背景模糊效果。

[filterConfig] 参数与 [filter]（借助 [ImageFilterConfig.new] 构造函数）等效，区别仅在于一些只有 [ImageFilterConfig] 才支持的特性（例如 [ImageFilterConfig.blur] 中的 `bounds` 参数）。
