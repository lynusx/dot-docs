---
title: State
slug: State-class
---

[StatefulWidget] 的逻辑和内部状态。

状态（state）指的是这样一种信息：（1）可以在组件构建时同步读取；（2）可能在组件的生命周期内发生变化。组件实现者有责任确保在这种状态发生变化时，使用 [State.setState] 及时通知 [State]。

[State] 对象由框架在膨胀（inflate）一个 [StatefulWidget] 以将其插入树中时，通过调用 [StatefulWidget.createState] 方法创建。因为给定的 [StatefulWidget] 实例可以被膨胀多次（例如该组件同时被纳入树中的多个位置），所以给定的 [StatefulWidget] 实例可能关联着多个 [State] 对象。类似地，如果一个 [StatefulWidget] 从树中移除后又重新插入树中，框架会再次调用 [StatefulWidget.createState] 来创建一个全新的 [State] 对象，从而简化 [State] 对象的生命周期。

[State] 对象拥有以下生命周期：

- 框架通过调用 [StatefulWidget.createState] 创建一个 [State] 对象。
- 新创建的 [State] 对象会关联一个 [BuildContext]。这种关联是永久性的：[State] 对象永远不会改变其 [BuildContext]。不过，[BuildContext] 本身可以连同其子树一起在树中移动。此时，该 [State] 对象被视为已 [mounted]。
- 框架调用 [initState]。[State] 的子类应该重写 [initState]，以执行依赖于 [BuildContext] 或该组件（在调用 [initState] 方法时分别可以通过 [context] 和 [widget] 属性获取）的一次性初始化操作。
- 框架调用 [didChangeDependencies]。[State] 的子类应该重写 [didChangeDependencies]，以执行涉及 [InheritedWidget] 的初始化操作。如果调用了 [BuildContext.dependOnInheritedWidgetOfExactType]，那么当所依赖的继承组件之后发生变化，或者该组件在树中移动时，[didChangeDependencies] 方法会再次被调用。
- 此时，该 [State] 对象已经完全初始化完毕，框架可能会多次调用其 [build] 方法，以获取该子树用户界面的描述。[State] 对象可以通过调用其 [setState] 方法主动请求重建其子树，这表明其内部状态发生了某种可能影响该子树用户界面的变化。
- 在此期间，父组件可能会重建，并请求树中此位置更新为显示一个拥有相同 [runtimeType] 和 [Widget.key] 的新组件。发生这种情况时，框架会将 [widget] 属性更新为指向新组件，然后以之前的组件作为参数调用 [didUpdateWidget] 方法。[State] 对象应该重写 [didUpdateWidget]，以响应其关联组件的变化（例如启动隐式动画）。框架总是在调用 [didUpdateWidget] 之后调用 [build]，这意味着在 [didUpdateWidget] 中调用 [setState] 是多余的。（另请参阅 [Element.rebuild] 处的讨论。）
- 在开发过程中，如果发生了热重载（无论是通过命令行 `flutter` 工具按下 `r` 触发，还是从 IDE 触发），都会调用 [reassemble] 方法。这提供了一个机会，可以重新初始化在 [initState] 方法中准备的任何数据。
- 如果包含该 [State] 对象的子树从树中移除（例如因为父级构建了一个拥有不同 [runtimeType] 或 [Widget.key] 的组件），框架会调用 [deactivate] 方法。子类应该重写这个方法，以清理此对象与树中其他元素之间的任何关联（例如，如果你曾向某个祖先提供了指向某个子孙 [RenderObject] 的指针）。
- 此时，框架可能会将此子树重新插入到树的另一部分。如果发生这种情况，框架会确保调用 [build]，让该 [State] 对象有机会适应其在树中的新位置。如果框架确实重新插入了此子树，会在该子树从树中移除的同一个动画帧结束之前完成。正因如此，[State] 对象可以将大部分资源的释放推迟到框架调用其 [dispose] 方法时再进行。
- 如果框架在当前动画帧结束前没有重新插入此子树，框架就会调用 [dispose]，这表示该 [State] 对象将永远不会再构建。子类应该重写这个方法，以释放此对象持有的任何资源（例如停止任何正在进行的动画）。
- 框架调用 [dispose] 之后，该 [State] 对象被视为已卸载（unmounted），[mounted] 属性为 false。此时调用 [setState] 是一个错误。生命周期的这个阶段是终态：无法重新挂载一个已经被释放的 [State] 对象。

另请参阅：

- [StatefulWidget]：承载 [State] 当前配置的地方，其文档中包含 [State] 的示例代码。
- [StatelessWidget]：在给定特定配置和环境状态的情况下，总是以相同方式构建的组件。
- [InheritedWidget]：用于引入子孙组件可读取的环境状态的组件。
- [Widget]：关于组件的总体概览。

## 实例属性

### context

无设置方法
此组件用于构建的树中位置。

框架会在用 [StatefulWidget.createState] 创建 [State] 对象之后、调用 [initState] 之前，将 [State] 对象与一个 [BuildContext] 关联起来。这种关联是永久性的：[State] 对象永远不会改变其 [BuildContext]。不过，[BuildContext] 本身可以在树中移动。

调用 [dispose] 之后，框架会切断该 [State] 对象与 [BuildContext] 之间的连接。

### mounted

无设置方法
此 [State] 对象当前是否位于某棵树中。

在创建 [State] 对象之后、调用 [initState] 之前，框架会通过将该 [State] 对象与一个 [BuildContext] 关联起来，从而将其"挂载"（mount）。该 [State] 对象会一直保持挂载状态，直到框架调用 [dispose]，此后框架将永远不会再要求该 [State] 对象执行 [build]。

除非 [mounted] 为 true，否则调用 [setState] 是一个错误。

### widget

无设置方法
当前配置。

[State] 对象的配置就是与之对应的 [StatefulWidget] 实例。这个属性由框架在调用 [initState] 之前初始化。如果父级将树中此位置更新为一个拥有与当前配置相同 [runtimeType] 和 [Widget.key] 的新组件，框架会将这个属性更新为指向新组件，然后调用 [didUpdateWidget]，并以旧配置作为参数传入。

## 实例方法

### activate

```dart
void activate()
```

当此对象在通过 [deactivate] 被移除之后，又被重新插入树中时调用。

在大多数情况下，[State] 对象被停用（deactivate）后，并 _不会_ 被重新插入树中，而是会调用其 [dispose] 方法，表示它已经可以被垃圾回收。

不过，在某些情况下，[State] 对象被停用后，框架会将其重新插入到树的另一部分（例如，由于使用了 [GlobalKey]，包含该 [State] 对象的子树从树中一个位置被嫁接到另一个位置）。如果发生这种情况，框架会调用 [activate]，让该 [State] 对象有机会重新获取它在 [deactivate] 中释放的任何资源。之后框架还会调用 [build]，让该对象有机会适应其在树中的新位置。如果框架确实重新插入了此子树，会在该子树从树中移除的同一个动画帧结束之前完成。正因如此，[State] 对象可以将大部分资源的释放推迟到框架调用其 [dispose] 方法时再进行。

框架在 [State] 对象首次插入树中时不会调用这个方法，而是会在那种情况下调用 [initState]。

这个方法的实现应该以调用继承方法开始，即 `super.activate()`。

另请参阅：

- [Element.activate]：当元素从"非活动"（inactive）生命周期状态转变为"活动"（active）状态时对应调用的方法。

### build

```dart
Widget build(BuildContext context)
```

描述此组件所代表的用户界面部分。

框架会在多种不同情况下调用这个方法，例如：

- 调用 [initState] 之后。
- 调用 [didUpdateWidget] 之后。
- 收到对 [setState] 的调用之后。
- 此 [State] 对象的某个依赖发生变化之后（例如上一次 [build] 所引用的某个 [InheritedWidget] 发生了变化）。
- 调用 [deactivate]、然后将该 [State] 对象重新插入到树中另一位置之后。

这个方法可能在每一帧都被调用，因此除了构建组件之外不应该有任何副作用。

框架会用这个方法返回的组件替换此组件下方的子树，具体是通过更新现有子树、还是移除子树并膨胀一棵新子树，取决于此方法返回的组件是否可以更新现有子树的根节点，这一点由调用 [Widget.canUpdate] 决定。

通常，实现会返回一系列新创建的组件，这些组件根据此组件构造函数的信息、给定的 [BuildContext]，以及此 [State] 对象的内部状态进行配置。

给定的 [BuildContext] 包含了关于此组件在树中构建位置的信息。例如，该上下文提供了树中此位置可用的继承组件集合。这个 [BuildContext] 参数始终与此 [State] 对象的 [context] 属性相同，并且在此对象的生命周期内保持不变。之所以在这里冗余地提供这个 [BuildContext] 参数，是为了让这个方法的签名与 [WidgetBuilder] 匹配。

## 设计讨论

### 为什么 [build] 方法在 [State] 上，而不是在 [StatefulWidget] 上？

将 `Widget build(BuildContext context)` 方法放在 [State] 上，而不是将 `Widget build(BuildContext context, State state)` 方法放在 [StatefulWidget] 上，能让开发者在继承 [StatefulWidget] 时拥有更大的灵活性。

例如，[AnimatedWidget] 是 [StatefulWidget] 的一个子类，它引入了一个抽象的 `Widget build(BuildContext context)` 方法供其子类实现。如果 [StatefulWidget] 已经拥有一个接收 [State] 参数的 [build] 方法，那么 [AnimatedWidget] 就将被迫把它的 [State] 对象暴露给子类，即便该 [State] 对象其实是 [AnimatedWidget] 的内部实现细节。

从概念上讲，[StatelessWidget] 本也可以用类似的方式实现为 [StatefulWidget] 的子类。如果 [build] 方法是在 [StatefulWidget] 上而不是在 [State] 上，这种做法就不再可能了。

将 [build] 函数放在 [State] 而不是 [StatefulWidget] 上，还有助于避免一类与闭包隐式捕获 `this` 相关的 bug。如果你在 [StatefulWidget] 的 [build] 函数中定义一个闭包，该闭包会隐式捕获 `this`（也就是当前的组件实例），并能访问该实例的（不可变）字段：

```dart
// (this is not valid Flutter code)
class MyButton extends StatefulWidgetX {
  MyButton({super.key, required this.color});

  final Color color;

  @override
  Widget build(BuildContext context, State state) {
    return SpecialWidget(
      handler: () { print('color: $color'); },
    );
  }
}
```

例如，假设父级构建 `MyButton` 时 `color` 为蓝色，那么打印函数中的 `$color` 会如预期那样指代蓝色。现在，假设父级用绿色重建了 `MyButton`。第一次构建时创建的闭包仍然隐式引用着原来的组件，即使该组件已经更新为绿色，`$color` 仍然会打印蓝色；如果这个闭包的存活时间超过了它所属的组件，它就会打印过时的信息。

相比之下，如果 [build] 函数放在 [State] 对象上，那么在 [build] 期间创建的闭包会隐式捕获 [State] 实例，而不是组件实例：

```dart
class MyButton extends StatefulWidget {
  const MyButton({super.key, this.color = Colors.teal});

  final Color color;
  // ...
}

class MyButtonState extends State<MyButton> {
  // ...
  @override
  Widget build(BuildContext context) {
    return SpecialWidget(
      handler: () { print('color: ${widget.color}'); },
    );
  }
}
```

现在当父级用绿色重建 `MyButton` 时，第一次构建创建的闭包仍然引用着那个 [State] 对象——它在多次重建之间被保留下来——但框架已经把该 [State] 对象的 [widget] 属性更新为指向新的 `MyButton` 实例，`${widget.color}` 就会如预期那样打印绿色。

另请参阅：

- [StatefulWidget]：其中包含关于性能注意事项的讨论。

### deactivate

```dart
void deactivate()
```

当此对象从树中移除时调用。

每当框架将此 [State] 对象从树中移除时，都会调用这个方法。在某些情况下，框架会将该 [State] 对象重新插入到树的另一部分（例如，由于使用了 [GlobalKey]，包含该 [State] 对象的子树从树中一个位置被嫁接到另一个位置）。如果发生这种情况，框架会调用 [activate]，让该 [State] 对象有机会重新获取它在 [deactivate] 中释放的任何资源。之后框架还会调用 [build]，让该 [State] 对象有机会适应其在树中的新位置。如果框架确实重新插入了此子树，会在该子树从树中移除的同一个动画帧结束之前完成。正因如此，[State] 对象可以将大部分资源的释放推迟到框架调用其 [dispose] 方法时再进行。

子类应该重写这个方法，以清理此对象与树中其他元素之间的任何关联（例如，如果你曾向某个祖先提供了指向某个子孙 [RenderObject] 的指针）。

这个方法的实现应该以调用继承方法结尾，即 `super.deactivate()`。

另请参阅：

- [dispose]：如果该组件被永久从树中移除，会在 [deactivate] 之后调用。

### didChangeDependencies

```dart
void didChangeDependencies()
```

当此 [State] 对象的某个依赖发生变化时调用。

例如，如果上一次调用 [build] 引用了某个之后发生变化的 [InheritedWidget]，框架就会调用这个方法通知此对象该变化。

这个方法也会在 [initState] 之后立即被调用。在这个方法中调用 [BuildContext.dependOnInheritedWidgetOfExactType] 是安全的。

子类很少重写这个方法，因为框架总是会在依赖变化后调用 [build]。有些子类确实会重写这个方法，因为它们需要在依赖变化时执行一些开销较大的操作（例如网络请求），而这些操作对每次构建来说开销都太大了。

### didUpdateWidget

```dart
void didUpdateWidget(covariant T oldWidget)
```

每当组件配置发生变化时调用。

如果父组件重建，并请求树中此位置更新为显示一个拥有相同 [runtimeType] 和 [Widget.key] 的新组件，框架会将此 [State] 对象的 [widget] 属性更新为指向新组件，然后以之前的组件作为参数调用这个方法。

重写这个方法以响应 [widget] 的变化（例如启动隐式动画）。

框架总是在调用 [didUpdateWidget] 之后调用 [build]，这意味着在 [didUpdateWidget] 中调用 [setState] 是多余的。

{@macro flutter.widgets.State.initState}

这个方法的实现应该以调用继承方法开始，即 `super.didUpdateWidget(oldWidget)`。

_关于这个方法何时被调用的更多信息，参见 [Element.rebuild] 处的讨论。_

### dispose

```dart
void dispose()
```

当此对象被永久从树中移除时调用。

框架会在此 [State] 对象将永远不会再构建时调用这个方法。框架调用 [dispose] 之后，该 [State] 对象被视为已卸载（unmounted），[mounted] 属性为 false。此时调用 [setState] 是一个错误。生命周期的这个阶段是终态：无法重新挂载一个已经被释放的 [State] 对象。

子类应该重写这个方法，以释放此对象持有的任何资源（例如停止任何正在进行的动画）。

{@macro flutter.widgets.State.initState}

这个方法的实现应该以调用继承方法结尾，即 `super.dispose()`。

## 注意事项

在开发者可能预期会调用这个方法的一些时机——例如应用关闭或通过平台原生方法关闭——它实际上 _不会_ 被调用。

### 应用关闭

无法预测应用何时会关闭。例如，用户的电池可能起火，用户可能把设备掉进游泳池，或者操作系统可能因为内存压力而单方面终止应用进程。

应用有责任确保即使面对这种突发的、计划外的终止，也能保持良好的行为。

要人为地让整个组件树被释放，可以考虑用类似 [SizedBox.shrink] 这样的组件调用 [runApp]。

要监听平台关闭消息（以及其他生命周期变化），可以考虑使用 [AppLifecycleListener] API。

{@macro flutter.widgets.runApp.dismissal}

关于如何更积极地释放资源，可以参考用于引导应用启动的方法（例如 [runApp] 或 [runWidget]）。

另请参阅：

- [deactivate]：在 [dispose] 之前调用。

### initState

```dart
void initState()
```

当此对象被插入树中时调用。

框架对它创建的每个 [State] 对象都会恰好调用一次这个方法。

重写这个方法，以执行依赖于此对象被插入树中的位置（即 [context]）或用于配置此对象的组件（即 [widget]）的初始化操作。

{@template flutter.widgets.State.initState}
如果 [State] 的 [build] 方法依赖于某个自身状态可能变化的对象——例如 [ChangeNotifier] 或 [Stream]，或者其他任何可以订阅以接收通知的对象——那么一定要在 [initState]、[didUpdateWidget] 和 [dispose] 中正确地进行订阅和取消订阅：

- 在 [initState] 中订阅该对象。
- 在 [didUpdateWidget] 中，如果更新后的组件配置需要替换该对象，则取消订阅旧对象并订阅新对象。
- 在 [dispose] 中取消订阅该对象。

{@endtemplate}

不应该在这个方法中使用 [BuildContext.dependOnInheritedWidgetOfExactType]。不过，[didChangeDependencies] 会紧接在这个方法之后被调用，可以在那里使用 [BuildContext.dependOnInheritedWidgetOfExactType]。

这个方法的实现应该以调用继承方法开始，即 `super.initState()`。

### reassemble

```dart
void reassemble()
```

{@macro flutter.widgets.Element.reassemble}

除了会调用这个方法之外，还可以保证在触发重新组装（reassemble）信号时会调用 [build] 方法。因此大多数组件不需要在 [reassemble] 方法中做任何事情。

另请参阅：

- [Element.reassemble]
- [BindingBase.reassembleApplication]
- [Image]：使用这个机制重新加载图片。

### setState

```dart
void setState(VoidCallback fn)
```

通知框架此对象的内部状态已经发生变化。

每当你改变一个 [State] 对象的内部状态时，都要在传给 [setState] 的函数中进行这个改变：

```dart
setState(() { _myState = newValue; });
```

提供的回调会被立即同步调用。它不能返回 future（该回调不能是 `async` 的），否则将无法明确状态究竟是何时被实际设置的。

调用 [setState] 会通知框架，此对象的内部状态发生了某种可能影响该子树用户界面的变化，从而使框架为此 [State] 对象安排一次 [build]。

如果只是直接改变状态而不调用 [setState]，框架可能不会安排 [build]，该子树的用户界面也可能不会更新以反映新状态。

通常建议 [setState] 方法只用于包装对状态的实际改变，而不包装任何可能与该改变相关的计算。例如，下面的代码递增了一个供 [build] 函数使用的值，然后将该改变写入磁盘，但只有递增操作被包装在 [setState] 中：

```dart
Future<void> _incrementCounter() async {
  setState(() {
    _counter++;
  });
  Directory directory = await getApplicationDocumentsDirectory(); // from path_provider package
  final String dirName = directory.path;
  await File('$dirName/counter.txt').writeAsString('$_counter');
}
```

有时，发生变化的状态位于某个不属于该组件 [State] 的其他对象中，但该组件仍然需要更新以响应新状态。这在 [Listenable]（例如 [AnimationController]）中尤为常见。

在这种情况下，好的做法是在传给 [setState] 的回调中留一段注释，说明具体是什么状态发生了变化：

```dart
void _update() {
  setState(() { /* The animation changed. */ });
}
//...
animation.addListener(_update);
```

在框架调用 [dispose] 之后调用这个方法是一个错误。可以通过检查 [mounted] 属性是否为 true，来判断调用这个方法是否合法。不过，更好的做法是取消掉任何可能触发 [setState] 的工作，而不是仅仅在调用 [setState] 之前检查 [mounted]，否则会浪费 CPU 周期。

## 设计讨论

这个 API 最初的版本是一个名为 `markNeedsBuild` 的方法，以便与 [RenderObject.markNeedsLayout]、[RenderObject.markNeedsPaint] 等方法保持一致。

然而，Flutter 框架早期的用户测试发现，人们调用 `markNeedsBuild()` 的频率远超必要。本质上，人们把它当作一个"护身符"来用——只要不确定是否需要调用它，就干脆调用一下，以防万一。

自然，这导致了应用中的性能问题。

当这个 API 被改为接收一个回调之后，这种做法大大减少了。一种假设是，要求开发者在回调中实际更新自己的状态，促使开发者更仔细地思考到底更新的是什么，从而改善了他们对何时应该调用这个方法的理解。

实际上，[setState] 方法的实现十分简单：它同步调用传入的回调，然后调用 [Element.markNeedsBuild]。

## 性能注意事项

调用这个函数的 _直接_ 开销很小，而且由于预期每帧最多只会调用一次，这点开销无论如何都可以忽略不计。尽管如此，最好还是避免冗余地调用这个函数（例如在紧密循环中），因为它确实涉及创建并调用一个闭包。这个方法是幂等的，每个 [State] 每帧调用多次没有任何好处。

然而，触发这个函数所带来的 _间接_ 开销是很高的：它会导致该组件重建，可能触发以该组件为根的整个子树重建，并进一步触发对应整个 [RenderObject] 子树的重新布局和重绘。

正因如此，这个方法只应该在检测到的状态变化确实会让 [build] 方法的结果产生有意义的变化时才调用。

另请参阅：

- [StatefulWidget]：其 API 文档中有一节讨论了与此相关的性能注意事项。
