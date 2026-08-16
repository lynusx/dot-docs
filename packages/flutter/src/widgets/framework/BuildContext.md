---
title: BuildContext
slug: BuildContext-class
---

用于表示组件在组件树中所处位置的句柄。

这个类提供了一组方法，可以在 [StatelessWidget.build] 方法以及 [State] 对象的方法中使用。

[BuildContext] 对象会被传给 [WidgetBuilder] 函数（例如 [StatelessWidget.build]），也可以通过 [State.context] 成员获取。一些静态函数（例如 [showDialog]、[Theme.of] 等）也会接收构建上下文，以便代表调用方组件执行操作，或获取专属于给定上下文的数据。

每个组件都有自己的 [BuildContext]，它会成为 [StatelessWidget.build] 或 [State.build] 函数所返回组件的父级上下文（对于 [RenderObjectWidget]，同样也是其任何子级的父级上下文）。

这意味着，在一个 build 方法内部，拥有该 build 方法的组件的构建上下文，和该 build 方法所返回的组件的构建上下文并不是同一个。这可能导致一些棘手的情况。例如，[Theme.of(context)] 会查找给定构建上下文最近的外层 [Theme]。如果组件 Q 的 build 方法在其返回的组件树中包含了一个 [Theme]，并尝试使用 [Theme.of] 传入自己的上下文，那么 Q 的 build 方法将找不到那个 [Theme] 对象，而只会找到作为组件 Q 祖先的那个 [Theme]。如果需要获取返回树中某个子部分的构建上下文，可以使用 [Builder] 组件：传给 [Builder.builder] 回调的构建上下文正是 [Builder] 自身的上下文。

例如，在下面的代码片段中，[ScaffoldState.showBottomSheet] 方法是在 build 方法自己创建的 [Scaffold] 组件上调用的。如果没有使用 [Builder]，而是直接使用 build 方法自身的 `context` 参数，则将找不到任何 [Scaffold]，[Scaffold.of] 函数也会返回 null。

```dart
@override
Widget build(BuildContext context) {
  // here, Scaffold.of(context) returns null
  return Scaffold(
    appBar: AppBar(title: const Text('Demo')),
    body: Builder(
      builder: (BuildContext context) {
        return TextButton(
          child: const Text('BUTTON'),
          onPressed: () {
            Scaffold.of(context).showBottomSheet(
              (BuildContext context) {
                return Container(
                  alignment: Alignment.center,
                  height: 200,
                  color: Colors.amber,
                  child: Center(
                    child: Column(
                      mainAxisSize: MainAxisSize.min,
                      children: <Widget>[
                        const Text('BottomSheet'),
                        ElevatedButton(
                          child: const Text('Close BottomSheet'),
                          onPressed: () {
                            Navigator.pop(context);
                          },
                        )
                      ],
                    ),
                  ),
                );
              },
            );
          },
        );
      },
    )
  );
}
```

某个特定 widget 的 [BuildContext] 会随着该 widget 在树中的位置变化而随时间改变。正因如此，这个类的方法所返回的值不应在单次同步函数执行之外被缓存。

{@youtube 560 315 https://www.youtube.com/watch?v=rIaaH87z1-g}

应避免保存 [BuildContext] 实例，因为一旦与其关联的 widget 从 widget 树中卸载，该实例就可能失效。
{@template flutter.widgets.BuildContext.asynchronous_gap}
如果 [BuildContext] 在异步间隙（即执行完某个异步操作之后）中被使用，建议在与其交互之前先检查 [mounted]，以判断该 context 是否仍然有效：

```dart
  @override
  Widget build(BuildContext context) {
    return OutlinedButton(
      onPressed: () async {
        await Future<void>.delayed(const Duration(seconds: 1));
        if (context.mounted) {
          Navigator.of(context).pop();
        }
      },
      child: const Text('Delayed pop'),
    );
  }
```

{@endtemplate}

[BuildContext] 对象实际上就是 [Element] 对象。使用 [BuildContext] 这个接口是为了避免开发者直接操作 [Element] 对象。

## 实例属性

### debugDoingBuild

无 setter
[widget] 当前是否正在更新 widget 树或渲染树。

对于 [StatefulWidget] 和 [StatelessWidget]，此标志在其各自的 build 方法执行期间为 true。[RenderObjectWidget] 会在创建或配置其关联的 [RenderObject] 期间将此值设为 true。其他 [Widget] 类型也可能在其生命周期中概念上类似的阶段将此值设为 true。

当此值为 true 时，[widget] 可以安全地通过调用 [dependOnInheritedElement] 或 [dependOnInheritedWidgetOfExactType] 来建立对某个 [InheritedWidget] 的依赖。

在 release 模式下访问此标志是无效的。

### mounted

无 setter
与此 context 关联的 [Widget] 当前是否已挂载到 widget 树中。

只有在 mounted 为 true 时，访问 [BuildContext] 的属性或调用其方法才是有效的。如果 mounted 为 false，会触发断言。

一旦卸载，给定的 [BuildContext] 就再也不会重新变为已挂载状态。

{@macro flutter.widgets.BuildContext.asynchronous_gap}

### owner

无 setter
此 context 的 [BuildOwner]。[BuildOwner] 负责管理此 context 的渲染管线。

### size

无 setter
[findRenderObject] 返回的 [RenderBox] 的尺寸。

此 getter 只有在布局阶段完成后才会返回有效结果，因此不能在 build 方法中调用它，只应在绘制回调或交互事件处理函数（例如手势回调）中调用。

关于一帧的不同阶段的详情，请参阅 [WidgetsBinding.drawFrame] 处的讨论。

此 getter 只有在 [findRenderObject] 确实返回一个 [RenderBox] 时才会返回有效结果。如果 [findRenderObject] 返回的渲染对象不是 [RenderBox] 的子类型（例如 [RenderView]），此 getter 在调试模式下会抛出异常，在 release 模式下则会返回 null。

从理论上讲，调用此 getter 开销相对较大（相对于树的深度为 O(N)），但实际上通常开销很低，因为树中通常存在许多渲染对象，所以到最近渲染对象的距离通常很短。

### widget

无 setter
作为此 [BuildContext] 的那个 [Element] 的当前配置。

## 实例方法

### dependOnInheritedElement

```dart
InheritedWidget dependOnInheritedElement(
  InheritedElement ancestor, {
  Object? aspect,
})
```

将此构建上下文注册到 [ancestor]，这样当 [ancestor] 的 widget 发生变化时，此构建上下文就会被重建。

返回 `ancestor.widget`。

此方法很少被直接调用。大多数应用应改用 [dependOnInheritedWidgetOfExactType]，它会在找到合适的 [InheritedElement] 祖先节点后调用此方法。

关于何时可以调用 [dependOnInheritedWidgetOfExactType] 的所有限定条件，同样适用于此方法。

### dependOnInheritedWidgetOfExactType

```dart
T? dependOnInheritedWidgetOfExactType({Object? aspect})
```

返回给定类型 `T` 的最近 widget，并对其建立依赖；如果没有找到合适的 widget，则返回 null。

找到的 widget 会是某个具体 [InheritedWidget] 子类的实例，调用 [dependOnInheritedWidgetOfExactType] 会将此构建上下文注册到返回的 widget 上。当该 widget 发生变化（或者引入了该类型的新 widget，或者该 widget 消失）时，此构建上下文就会被重建，以便从该 widget 获取新的值。

{@template flutter.widgets.BuildContext.dependOnInheritedWidgetOfExactType}
通常此方法是被 `of()` 静态方法（例如 [Theme.of]）隐式调用的。

不应在 widget 的构造函数或 [State.initState] 方法中调用此方法。虽然调用此方法实际上会将 [BuildContext] 注册为未来重建的依赖方，但构造函数和 [State.initState] 受生命周期约束，只在元素首次创建期间执行一次。

如果继承的值之后发生变化，框架会正确地触发 [State.build] 方法再次运行，但无法重新运行构造函数或 [State.initState]。因此，如果某些内部变量、控制器或副作用是在这些一次性方法中，用继承值的"快照"完成初始化的，它们就会保留其原始的、如今已过时的值。这会导致状态不同步：widget 的 [State.build] 方法可能在使用更新后的数据，而其内部逻辑却仍然绑定着 [State.initState] 期间捕获的陈旧数据。

为确保 widget 保持同步，请在 build 方法、布局与绘制回调，或 [State.didChangeDependencies] 中（直接或间接地）调用此方法。

[State.didChangeDependencies] 会在 [State.initState] 之后立即被调用，并且每当此 context 所依赖的继承 widget 发生变化时都会被重新调用，直到该 widget 或其某个祖先下一次被移动为止（例如因为某个祖先被添加或移除）。这使得 [State] 能够在 [State.build] 被调用之前，更新依赖于继承值的内部变量，或执行相应的初始化逻辑。

不应在 [State.dispose] 中调用此方法，因为此时元素树已不再稳定。要在该方法中引用某个祖先，应在 [State.didChangeDependencies] 中保存对该祖先的引用。在 widget 从树中移除时都会被调用的 [State.deactivate] 中使用此方法是安全的。

也可以在交互事件处理函数（例如手势回调）或定时器中调用此方法，一次性获取某个值，只要该值之后不会被缓存和/或复用即可。

调用此方法的开销为 O(1)（常数因子较小），但会导致该 widget 被更频繁地重建。

[aspect] 参数仅在 `T` 是支持局部更新的 [InheritedWidget] 子类（例如 [InheritedModel]）时才会用到。它指定了此 context 所依赖的是继承 widget 的哪个"方面"。
{@endtemplate}

### describeElement

```dart
DiagnosticsNode describeElement(
  String name, {
  DiagnosticsTreeStyle style = DiagnosticsTreeStyle.errorProperty,
})
```

返回与当前构建上下文关联的 [Element] 的描述。

`name` 通常类似于 "The element being rebuilt was" 这样的措辞。

另请参阅：

- [Element.describeElements]，可用于描述一组元素的列表。

### describeMissingAncestor

```dart
List<DiagnosticsNode> describeMissingAncestor({
  required Type expectedAncestorType,
})
```

添加一段描述，说明当前构建上下文的祖先树中缺少某个特定类型的 widget。

你可以在 [debugCheckHasMaterial] 中找到此方法的使用示例。

### describeOwnershipChain

```dart
DiagnosticsNode describeOwnershipChain(String name)
```

向错误报告中添加从某个特定 [Element] 出发的所有权链描述。

所有权链有助于调试某个元素的来源。

### describeWidget

```dart
DiagnosticsNode describeWidget(
  String name, {
  DiagnosticsTreeStyle style = DiagnosticsTreeStyle.errorProperty,
})
```

返回与当前构建上下文关联的 [Widget] 的描述。

`name` 通常类似于 "The widget being rebuilt was" 这样的措辞。

### dispatchNotification

```dart
void dispatchNotification(Notification notification)
```

从给定的构建上下文开始，让此通知冒泡。

该通知会被发送给作为给定 [BuildContext] 祖先节点、且类型参数匹配的任何 [NotificationListener] widget。

### findAncestorRenderObjectOfType

```dart
T? findAncestorRenderObjectOfType()
```

返回是给定类型 `T` 实例的最近祖先 [RenderObjectWidget] widget 的 [RenderObject] 对象。

{@template flutter.widgets.BuildContext.findAncestorRenderObjectOfType}
不应在 build 方法中使用此方法，因为如果此方法本应返回的值发生变化，该构建上下文不会因此而重建。一般来说，[dependOnInheritedWidgetOfExactType] 更适用于这类场景。此方法只在一些特殊情况下有用，即某个 widget 需要促使某个祖先改变其布局或绘制行为。例如，[Material] 就使用了此方法，使 [InkWell] widget 能够在 [Material] 的实际渲染对象上触发墨水飞溅（ink splash）效果。

调用此方法开销相对较大（相对于树的深度为 O(N)）。只有在已知此 widget 到目标祖先的距离较小且有界时，才应调用此方法。

不应在 [State.deactivate] 或 [State.dispose] 中调用此方法，因为此时 widget 树已不再稳定。要在这两个方法中引用某个祖先，应在 [State.didChangeDependencies] 中调用 [findAncestorRenderObjectOfType] 并保存对该祖先的引用。
{@endtemplate}

### findAncestorStateOfType

```dart
T? findAncestorStateOfType()
```

返回是给定类型 `T` 实例的最近祖先 [StatefulWidget] widget 的 [State] 对象。

{@template flutter.widgets.BuildContext.findAncestorStateOfType}
不应在 build 方法中使用此方法，因为如果此方法本应返回的值发生变化，该构建上下文不会因此而重建。一般来说，[dependOnInheritedWidgetOfExactType] 更适用于这类场景。此方法适用于以一次性的方式改变某个祖先 widget 的状态，例如让某个祖先滚动列表将此构建上下文的 widget 滚动到可见范围内，或者响应用户交互而移动焦点。

不过一般来说，更建议使用一个能在祖先节点中触发状态变化的回调，而不是像此方法这样的命令式写法。这样通常能带来更易维护、更易复用的代码，因为它让 widget 之间相互解耦。

调用此方法开销相对较大（相对于树的深度为 O(N)）。只有在已知此 widget 到目标祖先的距离较小且有界时，才应调用此方法。

不应在 [State.deactivate] 或 [State.dispose] 中调用此方法，因为此时 widget 树已不再稳定。要在这两个方法中引用某个祖先，应在 [State.didChangeDependencies] 中调用 [findAncestorStateOfType] 并保存对该祖先的引用。
{@endtemplate}

{@tool snippet}

```dart
ScrollableState? scrollable = context.findAncestorStateOfType<ScrollableState>();
```

{@end-tool}

### findAncestorWidgetOfExactType

```dart
T? findAncestorWidgetOfExactType()
```

返回给定类型 `T` 的最近祖先 widget，`T` 必须是某个具体 [Widget] 子类的类型。

{@template flutter.widgets.BuildContext.findAncestorWidgetOfExactType}
一般来说，[dependOnInheritedWidgetOfExactType] 更为实用，因为继承 widget 在发生变化时会触发消费者重建。此方法适合在交互事件处理函数（例如手势回调）中使用，或用于执行一次性任务，例如断言祖先中存在（或不存在）某种特定类型的 widget。某个 Widget 的 build 方法的返回值不应依赖于此方法的返回值，因为如果此方法的返回值发生变化，该构建上下文不会因此而重建。这可能导致 build 方法中使用的数据已经变化，但 widget 却没有被重建的情况。

调用此方法开销相对较大（相对于树的深度为 O(N)）。只有在已知此 widget 到目标祖先的距离较小且有界时，才应调用此方法。

不应在 [State.deactivate] 或 [State.dispose] 中调用此方法，因为此时 widget 树已不再稳定。要在这两个方法中引用某个祖先，应在 [State.didChangeDependencies] 中调用 [findAncestorWidgetOfExactType] 并保存对该祖先的引用。

如果所请求类型的 widget 没有出现在此 context 的祖先中，则返回 null。
{@endtemplate}

### findRenderObject

```dart
RenderObject? findRenderObject()
```

此 widget 当前的 [RenderObject]。如果此 widget 是 [RenderObjectWidget]，则此值是该 widget 为自己创建的渲染对象；否则，它是第一个后代 [RenderObjectWidget] 的渲染对象。

此方法只有在 build 阶段完成后才会返回有效结果，因此不能在 build 方法中调用它，只应在交互事件处理函数（例如手势回调）或布局、绘制回调中调用。如果 [State.mounted] 返回 false，调用此方法同样无效。

如果渲染对象是 [RenderBox]（这是常见情况），那么可以通过 [size] getter 获取该渲染对象的尺寸。这仅在布局阶段之后有效，因此只应在绘制回调或交互事件处理函数（例如手势回调）中查看。

关于一帧的不同阶段的详情，请参阅 [WidgetsBinding.drawFrame] 处的讨论。

从理论上讲，调用此方法开销相对较大（相对于树的深度为 O(N)），但实际上通常开销很低，因为树中通常存在许多渲染对象，所以到最近渲染对象的距离通常很短。

### findRootAncestorStateOfType

```dart
T? findRootAncestorStateOfType()
```

返回是给定类型 `T` 实例的最远祖先 [StatefulWidget] widget 的 [State] 对象。

{@template flutter.widgets.BuildContext.findRootAncestorStateOfType}
其功能方式与 [findAncestorStateOfType] 相同，但会持续访问后续的祖先节点，直到不再存在 `T` 类型的实例为止，然后返回最后找到的那一个。

这个操作同样是 O(N) 的，只不过这里的 N 指的是整棵 widget 树，而不是某个子树。
{@endtemplate}

### getElementForInheritedWidgetOfExactType

```dart
InheritedElement? getElementForInheritedWidgetOfExactType()
```

获取对应于给定类型 `T` 的最近 widget 的元素，`T` 必须是某个具体 [InheritedWidget] 子类的类型。

如果没有找到这样的元素，则返回 null。

{@template flutter.widgets.BuildContext.getElementForInheritedWidgetOfExactType}
调用此方法的开销为 O(1)（常数因子较小）。

此方法不会像 [dependOnInheritedWidgetOfExactType] 那样与目标建立依赖关系。

不应在 [State.dispose] 中调用此方法，因为此时元素树已不再稳定。要在该方法中引用某个祖先，应在 [State.didChangeDependencies] 中调用 [dependOnInheritedWidgetOfExactType] 并保存对该祖先的引用。在 widget 从树中移除时都会被调用的 [State.deactivate] 中使用此方法是安全的。
{@endtemplate}

### getInheritedWidgetOfExactType

```dart
T? getInheritedWidgetOfExactType()
```

返回给定 [InheritedWidget] 子类 `T` 的最近 widget；如果没有找到合适的祖先，则返回 null。

{@template flutter.widgets.BuildContext.getInheritedWidgetOfExactType}
此方法不会像更常用的 [dependOnInheritedWidgetOfExactType] 那样建立依赖，因此当 [InheritedWidget] 发生变化时，此 context 不会因此而重建。此函数适用于那些不希望建立依赖关系的少数场景。

不应在 [State.dispose] 中调用此方法，因为此时元素树已不再稳定。要在该方法中引用某个祖先，应在 [State.didChangeDependencies] 中保存对该祖先的引用。在 widget 从树中移除时都会被调用的 [State.deactivate] 中使用此方法是安全的。

也可以在交互事件处理函数（例如手势回调）或定时器中调用此方法，一次性获取某个值，只要该值之后不会被缓存和/或复用即可。

调用此方法的开销为 O(1)（常数因子较小）。
{@endtemplate}

### visitAncestorElements

```dart
void visitAncestorElements(ConditionalElementVisitor visitor)
```

遍历祖先链，从此构建上下文的 widget 的父级开始，对每一个祖先调用给定的参数。

{@template flutter.widgets.BuildContext.visitAncestorElements}
该回调会得到一个指向祖先 widget 对应 [Element] 对象的引用。遍历会在到达根 widget 时停止，或在回调返回 false 时停止。回调不得返回 null。

这在检查 widget 树时很有用。

调用此方法开销相对较大（相对于树的深度为 O(N)）。

不应在 [State.deactivate] 或 [State.dispose] 中调用此方法，因为此时元素树已不再稳定。要在这两个方法中引用某个祖先，应在 [State.didChangeDependencies] 中调用 [visitAncestorElements] 并保存对该祖先的引用。
{@endtemplate}

### visitChildElements

```dart
void visitChildElements(ElementVisitor visitor)
```

遍历此 widget 的各个子级。

{@template flutter.widgets.BuildContext.visitChildElements}
这在需要对已构建完成的子级应用更改、且不想等到下一帧才生效时很有用，尤其是在子级已知、且恰好只有一个子级（[StatefulWidget] 或 [StatelessWidget] 总是这种情况）的场景下。

对于对应 [StatefulWidget] 或 [StatelessWidget] 的构建上下文，调用此方法开销非常低（O(1)，因为只有一个子级）。

对于对应 [RenderObjectWidget] 的构建上下文，调用此方法可能开销较大（相对于子级数量为 O(N)）。

递归调用此方法开销极大（相对于后代数量为 O(N)），应尽量避免。一般来说，使用 [InheritedWidget] 让后代自行拉取数据，要比递归调用 [visitChildElements] 将数据向下推送给它们便宜得多。
{@endtemplate}
