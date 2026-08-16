---
title: StatefulWidget
slug: StatefulWidget-class
---

拥有可变状态的组件。

状态（state）指的是这样一种信息：（1）可以在组件构建时同步读取；（2）可能在组件的生命周期内发生变化。组件实现者有责任确保在这种状态发生变化时，使用 [State.setState] 及时通知 [State]。

有状态组件（StatefulWidget）通过构建一系列其他组件，来更具体地描述用户界面的一部分。这个构建过程会递归进行，直到用户界面的描述完全具体化（例如，完全由描述具体 [RenderObject] 的 [RenderObjectWidget] 组成）。

当你所描述的用户界面部分可以动态变化时，有状态组件就很有用，例如内部有一个由时钟驱动的状态，或者依赖于某些系统状态。对于只依赖对象自身配置信息以及组件被膨胀（inflate）时所在的 [BuildContext] 的组合，可以考虑使用 [StatelessWidget]。

{@youtube 560 315 https://www.youtube.com/watch?v=AqCMFXEmf3w}

[StatefulWidget] 实例本身是不可变的，它们将可变状态存储在由 [createState] 方法创建的独立 [State] 对象中，或者存储在该 [State] 所订阅的对象中，例如 [Stream] 或 [ChangeNotifier] 对象，这些对象的引用保存在 [StatefulWidget] 自身的 final 字段中。

每当框架膨胀一个 [StatefulWidget] 时都会调用 [createState]，这意味着如果同一个组件被插入到树中的多个位置，就可能会有多个 [State] 对象与之关联。类似地，如果一个 [StatefulWidget] 从树中移除后又重新插入树中，框架会再次调用 [createState] 来创建一个全新的 [State] 对象，从而简化 [State] 对象的生命周期。

如果创建者为 [key] 使用了 [GlobalKey]，那么 [StatefulWidget] 在树中从一个位置移动到另一个位置时会保留同一个 [State] 对象。因为使用 [GlobalKey] 的组件在树中至多只能出现在一个位置，所以使用 [GlobalKey] 的组件至多只关联一个元素。当带有全局键的组件从树中一个位置移动到另一个位置时，框架会利用这个特性，将与该组件关联的（唯一的）子树从旧位置嫁接到新位置（而不是在新位置重新创建子树）。与 [StatefulWidget] 关联的 [State] 对象会随着子树的其余部分一起被嫁接，这意味着在新位置会复用（而不是重新创建）该 [State] 对象。不过，要符合嫁接条件，组件必须在从旧位置移除的同一个动画帧内被插入到新位置。

## 性能注意事项

[StatefulWidget] 主要有两大类。

第一类是在 [State.initState] 中分配资源、在 [State.dispose] 中释放资源，但不依赖 [InheritedWidget]、也不调用 [State.setState] 的组件。这类组件通常用在应用或页面的根部，并通过 [ChangeNotifier]、[Stream] 或其他类似对象与子组件通信。遵循这种模式的有状态组件相对廉价（就 CPU 和 GPU 开销而言），因为它们只构建一次，之后就不再更新。因此，它们的 build 方法可以相对复杂和深层。

第二类是使用 [State.setState] 或依赖 [InheritedWidget] 的组件。这类组件通常会在应用生命周期内多次重建，因此尽量减小此类组件重建的影响就很重要。（它们也可能在 [State.initState] 或 [State.didChangeDependencies] 中分配资源，但关键在于它们会重建。）

有几种技巧可以用来减小有状态组件重建的影响：

- 将状态下推到叶子节点。例如，如果你的页面上有一个滴答走动的时钟，与其把状态放在页面顶层、每次时钟滴答都重建整个页面，不如创建一个专用的时钟组件，只更新它自己。

- 尽量减少 build 方法及其创建的组件间接创建的节点数量。理想情况下，一个有状态组件应该只创建一个组件，并且该组件是 [RenderObjectWidget]。（显然这并非总是可行，但组件越接近这个理想状态，效率就越高。）

- 如果某个子树不会变化，就缓存代表该子树的组件，并在每次可以使用时复用它。要做到这一点，可以将组件赋值给一个 `final` 状态变量，并在 build 方法中复用它。相比创建一个新的（但配置相同的）组件，复用组件的效率要高得多。另一种缓存策略是，把组件中可变的部分抽取到一个接受 child 参数的 [StatefulWidget] 中。

- 尽可能使用 `const` 组件。（这等价于缓存并复用一个组件。）

- 避免改变所创建子树的深度，或改变子树中任何组件的类型。例如，与其根据条件返回 child 本身或被 [IgnorePointer] 包裹的 child，不如始终用 [IgnorePointer] 包裹 child 组件，并控制 [IgnorePointer.ignoring] 属性。这是因为改变子树深度需要重建、布局并绘制整个子树，而仅改变属性所需的渲染树改动是最小的（例如对 [IgnorePointer] 来说，甚至完全不需要布局或重绘）。

- 如果由于某种原因必须改变深度，可以考虑用带有 [GlobalKey] 的组件包裹子树的公共部分，该 [GlobalKey] 在有状态组件的整个生命周期内保持不变。（如果没有其他组件可以方便地承载这个键，[KeyedSubtree] 组件可能对此有用。）

{@macro flutter.flutter.widgets.framework.prefer_const_over_helper}

这段视频进一步解释了为什么 `const` 构造函数很重要，以及为什么使用 [Widget] 比使用辅助方法更好。

{@youtube 560 315 https://www.youtube.com/watch?v=IOyq-eTRhvo}

关于组件重建机制的更多细节，参见 [Element.rebuild] 处的讨论。

{@tool snippet}

下面是一个名为 `YellowBird` 的有状态组件子类的骨架。

在这个例子中，[State] 并没有实际的状态。状态通常表示为私有成员字段。另外，通常组件会有更多构造函数参数，每个参数对应一个 `final` 属性。

```dart
class YellowBird extends StatefulWidget {
  const YellowBird({ super.key });

  @override
  State<YellowBird> createState() => _YellowBirdState();
}

class _YellowBirdState extends State<YellowBird> {
  @override
  Widget build(BuildContext context) {
    return Container(color: const Color(0xFFFFE306));
  }
}
```

{@end-tool}
{@tool snippet}

这个例子展示了更通用的组件 `Bird`，它可以被赋予一个颜色和一个 child，并拥有一些内部状态，可以通过调用一个方法来改变这些状态：

```dart
class Bird extends StatefulWidget {
  const Bird({
    super.key,
    this.color = const Color(0xFFFFE306),
    this.child,
  });

  final Color color;
  final Widget? child;

  @override
  State<Bird> createState() => _BirdState();
}

class _BirdState extends State<Bird> {
  double _size = 1.0;

  void grow() {
    setState(() { _size += 0.1; });
  }

  @override
  Widget build(BuildContext context) {
    return Container(
      color: widget.color,
      transform: Matrix4.diagonal3Values(_size, _size, 1.0),
      child: widget.child,
    );
  }
}
```

{@end-tool}

按照惯例，组件的构造函数只使用命名参数。同样按照惯例，第一个参数是 [key]，最后一个参数是 `child`、`children` 或类似的参数。

另请参阅：

- [State]：承载 [StatefulWidget] 背后逻辑的地方。
- [StatelessWidget]：在给定特定配置和环境状态的情况下，总是以相同方式构建的组件。
- [InheritedWidget]：用于引入子孙组件可读取的环境状态的组件。

## 构造函数

### new

```dart
const StatefulWidget({Key? key})
```

为子类初始化 [key]。

## 实例方法

### createElement

```dart
StatefulElement createElement()
```

重写
创建一个 [StatefulElement]，用于管理此组件在树中的位置。

子类很少需要重写这个方法。

### createState

```dart
State createState()
```

在树中的给定位置为此组件创建可变状态。

子类应该重写这个方法，返回其关联 [State] 子类的一个新创建的实例：

```dart
@override
State<SomeWidget> createState() => _SomeWidgetState();
```

在 [StatefulWidget] 的生命周期内，框架可能会多次调用这个方法。例如，如果该组件被插入到树中的多个位置，框架会为每个位置分别创建一个 [State] 对象。类似地，如果该组件从树中移除后又重新插入树中，框架会再次调用 [createState] 来创建一个全新的 [State] 对象，从而简化 [State] 对象的生命周期。
