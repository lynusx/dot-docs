---
title: ScrollController
slug: ScrollController-class
---

控制一个可滚动组件。

滚动控制器通常作为成员变量存储在 [State] 对象中，并在每次 [State.build] 时被复用。一个滚动控制器可以用来控制多个可滚动组件，但某些操作（比如读取滚动 [offset]）要求该控制器只与单个可滚动组件配合使用。

滚动控制器会创建一个 [ScrollPosition]，用于管理单个 [Scrollable] 组件特有的状态。若要使用自定义的 [ScrollPosition]，可以继承 [ScrollController] 并重写 [createScrollPosition]。

{@macro flutter.widgets.scrollPosition.listening}

通常与 [ListView]、[GridView]、[CustomScrollView] 搭配使用。

另请参阅：

- [ListView]、[GridView]、[CustomScrollView]，均可由 [ScrollController] 控制。
- [Scrollable]，创建 [ScrollPosition] 对象并将其与 [ScrollController] 对象关联的更底层组件。
- [PageController]，用于控制 [PageView] 的类似对象。
- [ScrollPosition]，管理单个滚动组件的滚动偏移量。
- [ScrollNotification] 和 [NotificationListener]，可用于监听滚动发生，而无需使用 [ScrollController]。

## 构造函数

### new

```dart
ScrollController({
  double initialScrollOffset = 0.0,
  bool keepScrollOffset = true,
  String? debugLabel,
  ScrollControllerCallback? onAttach,
  ScrollControllerCallback? onDetach,
})
```

为一个可滚动组件创建控制器。

## 实例属性

### debugLabel

用于 [toString] 输出的标签，旨在帮助在调试输出中识别滚动控制器实例。

### hasClients

无 setter
是否已有 [ScrollPosition] 对象通过 [attach] 方法附加到该 [ScrollController]。

如果此值为 false，则不得调用与 [ScrollPosition] 交互的成员，例如 [position]、[offset]、[animateTo] 和 [jumpTo]。

### initialScrollOffset

无 setter
用作 [offset] 的初始值。

如果 [keepScrollOffset] 为 false，或尚未保存过滚动偏移量，那么新创建并附加到此控制器的 [ScrollPosition] 对象的偏移量将被初始化为此值。

默认值为 0.0。

### keepScrollOffset

每次滚动完成时，将当前的滚动 [offset] 保存到 [PageStorage] 中，并在该控制器所对应的可滚动组件被重新创建时恢复该偏移量。

如果此属性设为 false，滚动偏移量将永远不会被保存，滚动偏移量始终使用 [initialScrollOffset] 来初始化。如果为 true（默认值），则在该控制器所对应的可滚动组件首次创建时使用初始滚动偏移量，因为此时还没有可恢复的滚动偏移量。此后，保存的偏移量将被恢复，[initialScrollOffset] 将被忽略。

另请参阅：

- [PageStorageKey]，当同一路由中出现多个可滚动组件时应使用它，以区分用于保存滚动偏移量的各个 [PageStorage] 位置。

### offset

无 setter
该可滚动组件当前的滚动偏移量。

要求该控制器只控制恰好一个可滚动组件。

### onAttach

当某个 [ScrollPosition] 附加到该滚动控制器时调用。

由于滚动位置要等到 [Scrollable] 真正构建完成后才会附加，因此可以借此响应新位置的附加事件。

在滚动位置附加的那一刻，诸如 [ScrollMetrics.maxScrollExtent] 之类的 [ScrollMetrics] 尚不可用。这些值要等到 [Scrollable] 完成其内容的布局，并计算出内容的完整范围等信息后才会确定。可以使用 [ScrollPosition.hasContentDimensions] 来判断这些度量值何时可用，也可以使用 [ScrollMetricsNotification]，详见下文进一步讨论。

{@tool dartpad}
本示例展示了如何使用 [ScrollController.onAttach] 为 [ScrollPosition.isScrollingNotifier] 添加监听器。它用于在滚动发生时改变 [AppBar] 的颜色。

** See code in examples/api/lib/widgets/scroll_position/scroll_controller_on_attach.0.dart **
{@end-tool}

### onDetach

当某个 [ScrollPosition] 从该滚动控制器分离时调用。

{@tool dartpad}
本示例展示了如何结合使用 [ScrollController.onAttach] 和 [ScrollController.onDetach]，为 [ScrollPosition.isScrollingNotifier] 添加监听器。它用于在滚动发生时改变 [AppBar] 的颜色。

** See code in examples/api/lib/widgets/scroll_position/scroll_controller_on_attach.0.dart **
{@end-tool}

### position

无 setter
返回已附加的 [ScrollPosition]，可从中获取 [ScrollView] 的实际滚动偏移量。

只有在仅附加了一个位置的情况下，调用此方法才有效。

### positions

无 setter
当前已附加的所有位置。

不应直接修改此值。可以使用 [attach] 和 [detach] 来添加和移除 [ScrollPosition] 对象。

## 实例方法

### animateTo

```dart
Future<void> animateTo(
  double offset, {
  required Duration duration,
  required Curve curve,
})
```

将位置从当前值动画过渡到给定值。

任何正在进行的动画都会被取消。如果用户当前正在滚动，该操作也会被取消。

无论动画是正常结束还是被提前中断，返回的 [Future] 都会在动画结束时完成。

当用户尝试手动滚动、有其他活动开始、或动画到达视口边缘并尝试过滚动时，动画都会被中断。（如果 [ScrollPosition] 不会过滚动，而是允许滚动超出范围，那么超出范围本身不会中断动画。）

该动画不受视口或内容尺寸变化的影响。

对于像 [ListView.builder] 这样惰性构建内容的可滚动组件，基于 [ScrollPosition.maxScrollExtent] 得到的值可能只是一个估计值。由于动画目标是根据当前 [ScrollMetrics.maxScrollExtent] 的估计值计算出来的，它可能无法到达当前缓存范围之外新增加的内容；在动画过程中，即使有更多子组件被布局出来，该目标也不会更新。若要显示某个已构建的子组件，请使用该子组件的 [BuildContext] 调用 [Scrollable.ensureVisible]。

动画完成后，如果滚动位置的值不稳定（例如滚动超出了范围，此时滚动位置通常会回弹），滚动位置会尝试开始一个惯性滚动（ballistic）活动。

duration 不能为零。若要在没有动画的情况下跳转到某个特定值，请使用 [jumpTo]。

在组件测试中调用 [animateTo] 时，`await` 返回的 [Future] 可能导致测试挂起并超时。此时应改用 [WidgetTester.pumpAndSettle]。

### attach

```dart
void attach(ScrollPosition position)
```

将给定的位置注册到此控制器。

此函数返回后，该控制器上的 [animateTo] 和 [jumpTo] 方法将操作给定的这个位置。

### createScrollPosition

```dart
ScrollPosition createScrollPosition(
  ScrollPhysics physics,
  ScrollContext context,
  ScrollPosition? oldPosition,
)
```

创建一个供 [Scrollable] 组件使用的 [ScrollPosition]。

子类可以重写此函数，以自定义其所控制的可滚动组件所使用的 [ScrollPosition]。例如，[PageController] 重写了此函数，以返回一个面向分页的滚动位置子类，从而在可滚动组件调整大小时保持同一页可见。

默认情况下，返回一个 [ScrollPositionWithSingleContext]。

这些参数通常会被传递给正在创建的 [ScrollPosition]：

- `physics`：一个 [ScrollPhysics] 实例，决定 [ScrollPosition] 应如何响应用户交互、在松手或甩动后应如何模拟滚动等。该值不会为 null，通常来自创建 [Scrollable] 的 [ScrollView] 或其他组件；若未提供，则来自环境中的 [ScrollConfiguration]。
- `context`：用于与将要持有该 [ScrollPosition] 的对象（通常就是 [Scrollable] 本身）通信的 [ScrollContext]。
- `oldPosition`：如果这不是首次为该 [Scrollable] 创建 [ScrollPosition]，此参数就是上一个实例。当环境发生变化、[Scrollable] 需要重新创建 [ScrollPosition] 对象时会用到它。首次创建 [ScrollPosition] 时该值为 null。

### debugFillDescription

```dart
void debugFillDescription(List<String> description)
```

向给定的描述中添加额外信息，供 [toString] 使用。

此方法使子类更容易协同提供高质量的 [toString] 实现。[ScrollController] 基类的 [toString] 实现会调用 [debugFillDescription]，以收集来自子类的有用信息并纳入其返回值中。

此方法的实现应以调用继承方法开始，如 `super.debugFillDescription(description)`。

### detach

```dart
void detach(ScrollPosition position)
```

将给定的位置从此控制器中注销。

此函数返回后，该控制器上的 [animateTo] 和 [jumpTo] 方法将不再操作给定的这个位置。

### jumpTo

```dart
void jumpTo(double value)
```

将滚动位置从当前值直接跳转到给定值，不做动画，也不检查新值是否在有效范围内。

任何正在进行的动画都会被取消。如果用户当前正在滚动，该操作也会被取消。

如果此方法改变了滚动位置，将会依次分发开始/更新/结束滚动通知。此方法不会产生任何过滚动通知。

跳转完成后会立即启动一个惯性滚动（ballistic）活动，以防该值超出了有效范围。
