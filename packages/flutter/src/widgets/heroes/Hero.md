---
title: Hero
slug: Hero-class
---

一个将其子组件标记为 [hero 动画](https://docs.flutter.dev/ui/animations/hero-animations)候选对象的组件。

当使用 [Navigator] push 或 pop 一个 [PageRoute] 时，整个屏幕的内容都会被替换：旧路由消失，新路由出现。如果两个路由上存在一个共同的视觉特征元素，那么在路由转场过程中让该元素实际地从一个页面移动到另一个页面，有助于让用户明确该特征元素的位置变化，这样的动画被称为 _hero 动画_。在转场期间，hero 组件会在 Navigator 的 overlay 中“飞行”，并且在飞行过程中，默认情况下它们不会显示在新旧路由中的原始位置上。

要将某个组件标记为这样的特征元素，可以用 [Hero] 组件将其包裹起来。导航发生时，各路由上的 [Hero] 组件会由 [HeroController] 识别。对于每一对拥有相同 tag 的 [Hero] 组件，都会触发一次 hero 动画。

如果导航发生时某个 [Hero] 已经处于飞行状态，其飞行动画会被重定向到新的目的地。默认情况下，转场期间飞行中显示的组件是目标路由的 [Hero] 的子组件。

要触发 Hero 动画，该 Hero 必须在新页面动画的第一帧就已存在。

同一个路由中，每个 [tag] 对应的 [Hero] 不能超过一个。

{@youtube 560 315 https://www.youtube.com/watch?v=Be9UH1kXFDw}

{@tool dartpad}
此示例展示了在 [ListTile] 中使用 [Hero] 的方式。

点击被 Hero 包裹的矩形会触发一次 hero 动画，因为此时会 push 一个新的 [MaterialPageRoute]。该矩形的大小和位置都会产生动画效果。

两个组件使用了相同的 [Hero.tag]。

Hero 组件利用匹配的 tag 来识别并执行这个动画。

** See code in examples/api/lib/widgets/heroes/hero.0.dart **
{@end-tool}

{@tool dartpad}
此示例展示了分别使用默认 tween 和自定义 rect tween 的 [Hero] 飞行动画。

** See code in examples/api/lib/widgets/heroes/hero.1.dart **
{@end-tool}

## 讨论

要让这一切正常工作，hero 与 [Navigator] 的 [Overlay] [Stack] 必须是轴对齐（axis-aligned）的。每个参与动画的 Hero 的左上角和右下角坐标会先转换为全局坐标，再从全局坐标转换到该 [Stack] 的坐标空间中，并且在动画持续期间，整个 Hero 子树会被从其原始位置“提取”出来，定位到该 stack 上。如果 [Hero] 不是轴对齐的，这个过程会以相当难看的方式失败。请不要旋转你的 hero！

要让动画效果看起来自然，两处 hero 对应的组件树基本保持一致是至关重要的。默认情况下，转场使用的是*目标（target）*一侧的组件：从路由 A 前往路由 B 时，路由 B 的 hero 组件会被叠放在路由 A 的 hero 组件之上。此外，如果 [Hero] 子树的外观依赖于某个 [InheritedWidget]（例如 [MediaQuery] 或 [Theme]），那么由于路由 A 和路由 B 提供的这类 [InheritedWidget] 不同，hero 动画在开始或结束时可能会出现不连续的跳变。可以考虑提供一个自定义的 [flightShuttleBuilder] 来确保转场平滑。默认的 [flightShuttleBuilder] 会对 [MediaQuery] 的内边距进行插值。如果你的 [Hero] 组件使用了自定义的 [InheritedWidget]，并且动画出现了不连续的情况，可以尝试通过 [flightShuttleBuilder] 提供自定义的飞行过渡效果。

默认情况下，在转场组件于两个路由上方进行飞行动画期间，路由 A 和路由 B 各自的 hero 都会被隐藏。一旦转场开始飞行，可以使用 [placeholderBuilder] 在它们原来的位置上改为显示一个自定义组件。

在转场过程中，转场组件会以动画方式移动到路由 B 中 hero 的位置，随后该组件会被插入到路由 B 中。当从 B 返回 A 时，默认情况下，路由 A 的 hero 组件会被叠放在路由 B 的 hero 组件原先所在的位置，随后动画沿相反方向进行。

### 嵌套 Navigator

如果其中一个或两个路由都包含嵌套的 [Navigator]，那么只有*那些嵌套 [Navigator]* 中最上层路由（由 [Route.isCurrent] 定义）所包含的 [Hero] 才会被纳入动画考量。与非嵌套的情况一样，嵌套 [Navigator] 中包含这些 [Hero] 的最上层路由也必须是 [PageRoute]。

## Hero 转场的组成部分

![展示 Hero 转场各组成部分的示意图。](https://flutter.github.io/assets-for-api-docs/assets/interaction/heroes.png)

## 构造函数

### new

```dart
const Hero({
  Key? key,
  required Object tag,
  CreateRectTween? createRectTween,
  HeroFlightShuttleBuilder? flightShuttleBuilder,
  HeroPlaceholderBuilder? placeholderBuilder,
  bool transitionOnUserGestures = false,
  Curve curve = Curves.fastOutSlowIn,
  Curve? reverseCurve,
  required Widget child,
})
```

创建一个 hero。

[child] 参数及其所有后代都不能是 [Hero]。

## 实例属性

### child

在 [Navigator] push 或 pop 转场期间，会从一个路由“飞”到另一个路由的组件子树。

该子树的外观应与应用中其他拥有相同 [tag] 的 hero 子树外观相似。缩放和宽高比的变化在 hero 动画中效果良好，而布局或组合方式的变化则不然。

{@macro flutter.widgets.ProxyWidget.child}

### createRectTween

定义目标 hero 的边界在从起始路由飞向目标路由的过程中如何变化。

一次 hero 飞行始于目标 hero 的 [child] 与起始 hero 的子组件对齐。该回调返回的 [Tween<Rect>] 用于在飞行动画的值从 0.0 变化到 1.0 的过程中，计算 hero 的边界。

如果此属性为 null（默认值），则会使用 [HeroController.createRectTween] 的值。[MaterialApp] 创建的 [HeroController] 会创建一个 [MaterialRectArcTween]。

### curve

正向过程中使用的曲线。

默认值为 [Curves.fastOutSlowIn]。

### flightShuttleBuilder

可选的重写项，用于提供在 hero 飞行过程中显示的组件。

这个飞行中的组件可以依赖于路由转场的动画，也可以依赖于传入路由和传出路由中 [Hero] 后代组件及其布局。

当源 [Hero] 和目标 [Hero] 都提供了 [flightShuttleBuilder] 时，以目标一方的 [flightShuttleBuilder] 为准。

如果都未提供，默认在飞行过程中显示目标路由的 Hero 子组件。

## 限制

如果 [flightShuttleBuilder] 构建的组件参与了某次 [Navigator] push 转场，那么该组件及其后代都不能拥有任何已在源 Hero 的后代组件中使用过的 [GlobalKey]。这是因为在 Hero 飞行动画期间，这两棵子树都会被包含在组件树中，而 [GlobalKey] 在整棵组件树范围内必须是唯一的。

如果上述 [GlobalKey] 对你的应用而言是必不可少的，可以考虑为源 Hero 提供一个自定义的 [placeholderBuilder]，以避免 [GlobalKey] 冲突，例如构建一个保持 Hero [child] 原始大小的空 [SizedBox]。

### placeholderBuilder

一旦飞行开始，留在原处、代替 Hero 的 [child] 的占位组件。

默认情况下，该占位组件是一个保持 Hero 子组件原始大小的空 [SizedBox]，除非该 Hero 是某次 [Navigator] push 转场中的源 Hero，在这种情况下，[child] 将成为该占位组件的后代，并在该 Hero 飞行期间保持 [Offstage] 状态。

### reverseCurve

反向过程中使用的曲线。

如果此属性为 null，将使用 [Hero.curve].flipped。

### tag

该特定 hero 的标识符。如果该 hero 的 tag 与我们正在导航前往或离开的 [PageRoute] 上某个 hero 的 tag 相匹配，就会触发一次 hero 动画。

### transitionOnUserGestures

当 [PageRoute] 的转场是由用户手势触发时（例如 iOS 上的返回滑动手势），是否执行 hero 转场。

如果起始路由和目标路由上具有相同 [tag] 的 [Hero] 都将 [transitionOnUserGestures] 设为 true，那么返回滑动手势将触发与以编程方式触发的 push 或 pop 相同的 hero 动画。

要使手势触发的 hero 转场生效，被返回到的路由或最底层的路由，也必须将 [PageRoute.maintainState] 设为 true。

默认值为 false。
