---
title: StatelessWidget
slug: StatelessWidget-class
---

不需要可变状态的组件。

无状态组件（StatelessWidget）通过构建一系列其他组件，来更具体地描述用户界面的一部分。这个构建过程会递归进行，直到用户界面的描述完全具体化（例如，完全由描述具体 [RenderObject] 的 [RenderObjectWidget] 组成）。

{@youtube 560 315 https://www.youtube.com/watch?v=wE7khGHVkYY}

当你所描述的用户界面部分不依赖除对象自身配置信息和组件被膨胀（inflate）时所在的 [BuildContext] 之外的任何东西时，无状态组件就很有用。对于可以动态变化的组合，例如内部有一个由时钟驱动的状态，或者依赖于某些系统状态，可以考虑使用 [StatefulWidget]。

## 性能注意事项

无状态组件的 [build] 方法通常只在三种情况下被调用：组件首次插入树中时、组件父级更改其配置时（参见 [Element.rebuild]），以及它所依赖的 [InheritedWidget] 发生变化时。

如果一个组件的父级会经常改变该组件的配置，或者该组件依赖的继承组件频繁变化，那么优化 [build] 方法的性能对保持流畅的渲染性能就很重要。

有几种技巧可以用来减小无状态组件重建的影响：

- 尽量减少 build 方法及其创建的组件间接创建的节点数量。例如，与其用一大堆精心排布的 [Row]、[Column]、[Padding] 和 [SizedBox] 来以某种精巧的方式定位单个子组件，不如直接使用一个 [Align] 或 [CustomSingleChildLayout]。与其用多层 [Container] 加 [Decoration] 精细叠加来绘制恰到好处的图形效果，不如使用单个 [CustomPaint] 组件。

- 尽可能使用 `const` 组件，并为该组件提供 `const` 构造函数，以便该组件的使用者也能这样做。

- 考虑将无状态组件重构为有状态组件，以便使用 [StatefulWidget] 中描述的一些技巧，例如缓存子树的公共部分，以及在改变树结构时使用 [GlobalKey]。

- 如果由于使用了 [InheritedWidget] 而导致该组件很可能被频繁重建，可以考虑将无状态组件重构为多个组件，并把树中会变化的部分下推到叶子节点。例如，与其构建一个由四个组件组成、最内层组件依赖于 [Theme] 的树，不如把构建最内层组件的那部分 build 函数提取成它自己的组件，这样主题变化时只需要重建最内层组件。
  {@template flutter.flutter.widgets.framework.prefer_const_over_helper}
- 在尝试创建一段可复用的 UI 时，优先使用组件而不是辅助方法。例如，如果曾经用一个函数来构建组件，那么调用 [State.setState] 就会要求 Flutter 完全重建所返回的外层组件。如果改用 [Widget]，Flutter 就能高效地只重新渲染那些真正需要更新的部分。更进一步，如果创建的组件是 `const` 的，Flutter 就能省去大部分重建工作。
  {@endtemplate}

这段视频进一步解释了为什么 `const` 构造函数很重要，以及为什么使用 [Widget] 比使用辅助方法更好。

{@youtube 560 315 https://www.youtube.com/watch?v=IOyq-eTRhvo}

{@tool snippet}

下面是一个名为 `GreenFrog` 的无状态组件子类的骨架。

通常，组件会有更多构造函数参数，每个参数对应一个 `final` 属性。

```dart
class GreenFrog extends StatelessWidget {
  const GreenFrog({ super.key });

  @override
  Widget build(BuildContext context) {
    return Container(color: const Color(0xFF2DBD3A));
  }
}
```

{@end-tool}

{@tool snippet}

下一个例子展示了更通用的组件 `Frog`，它可以被赋予一个颜色和一个 child：

```dart
class Frog extends StatelessWidget {
  const Frog({
    super.key,
    this.color = const Color(0xFF2DBD3A),
    this.child,
  });

  final Color color;
  final Widget? child;

  @override
  Widget build(BuildContext context) {
    return ColoredBox(color: color, child: child);
  }
}
```

{@end-tool}

按照惯例，组件的构造函数只使用命名参数。同样按照惯例，第一个参数是 [key]，最后一个参数是 `child`、`children` 或类似的参数。

另请参阅：

- [StatefulWidget] 与 [State]：用于在生命周期中可以多次以不同方式构建的组件。
- [InheritedWidget]：用于引入子孙组件可读取的环境状态的组件。

## 构造函数

### new

```dart
const StatelessWidget({Key? key})
```

为子类初始化 [key]。

## 实例方法

### build

```dart
Widget build(BuildContext context)
```

描述此组件所代表的用户界面部分。

框架会在这个组件以给定 [BuildContext] 插入树中时，以及此组件的依赖发生变化时（例如此组件所引用的某个 [InheritedWidget] 发生变化），调用这个方法。这个方法可能在每一帧都被调用，因此除了构建组件之外不应该有任何副作用。

框架会用这个方法返回的组件替换此组件下方的子树，具体是通过更新现有子树、还是移除子树并膨胀一棵新子树，取决于此方法返回的组件是否可以更新现有子树的根节点，这一点由调用 [Widget.canUpdate] 决定。

通常，实现会返回一系列新创建的组件，这些组件根据此组件构造函数的信息以及给定的 [BuildContext] 进行配置。

给定的 [BuildContext] 包含了关于此组件在树中构建位置的信息。例如，该上下文提供了树中此位置可用的继承组件集合。如果一个组件在树中被移动，或者同时被插入到树中的多个位置，那么随着时间推移，同一个组件可能会以多个不同的 [BuildContext] 参数被构建。

这个方法的实现必须只依赖于：

- 该组件的字段，这些字段本身不能随时间变化；以及
- 通过 [BuildContext.dependOnInheritedWidgetOfExactType] 从 `context` 获取的任何环境状态。

如果一个组件的 [build] 方法需要依赖其他任何东西，应该改用 [StatefulWidget]。

另请参阅：

- [StatelessWidget]：其中包含关于性能注意事项的讨论。

### createElement

```dart
StatelessElement createElement()
```

重写
创建一个 [StatelessElement]，用于管理此组件在树中的位置。

子类很少需要重写这个方法。
