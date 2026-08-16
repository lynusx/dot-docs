---
title: Navigator
slug: Navigator-class
---

一个以栈规则管理一组子组件的组件。

许多应用会在其组件层级的顶部附近放置一个 navigator，以便使用 [Overlay] 展示其逻辑历史记录，最近访问过的页面在视觉上位于较旧页面之上。利用这种模式，navigator 可以通过在 overlay 中移动组件，实现从一个页面到另一个页面的视觉过渡。类似地，navigator 也可以通过把对话框组件放置在当前页面之上来显示对话框。

## 使用 Pages API

如果提供了 [Navigator.pages]，[Navigator] 会将其转换为一个 [Route] 栈。[Navigator.pages] 的变化会触发对该 [Route] 栈的更新。[Navigator] 会更新其路由，使之与 [Navigator.pages] 的新配置相匹配。要使用此 API，可以创建一个 [Page] 子类，并为 [Navigator.pages] 定义一个 [Page] 列表。同时还需要提供一个 [Navigator.onPopPage] 回调，以便在出栈时正确清理输入的页面。

默认情况下，[Navigator] 会使用 [DefaultTransitionDelegate] 来决定路由如何过渡进入或离开屏幕。要自定义它，可以定义一个 [TransitionDelegate] 子类，并将其提供给 [Navigator.transitionDelegate]。

关于使用 pages API 的更多信息，请参阅 [Router] 组件。

## 使用 Navigator API

移动应用通常通过称为"屏幕"或"页面"的全屏元素来展示其内容。在 Flutter 中，这些元素被称为路由，由 [Navigator] 组件管理。navigator 管理一个 [Route] 对象栈，并提供两种管理该栈的方式：声明式 API [Navigator.pages]，或命令式 API [Navigator.push] 和 [Navigator.pop]。

当你的用户界面符合这种栈的范式——用户应该能够返回*导航*到栈中较早的元素——使用路由和 Navigator 就是合适的。在某些平台上（例如 Android），系统 UI 会提供一个返回按钮（位于应用范围之外），让用户能够导航回应用栈中较早的路由。在没有这种内置导航机制的平台上，使用 [AppBar]（通常用在 [Scaffold.appBar] 属性中）可以自动添加一个供用户导航的返回按钮。

### 显示一个全屏路由

虽然你可以直接创建一个 navigator，但更常见的做法是使用由 `Router` 创建的 navigator，而 `Router` 本身是由 [WidgetsApp] 或 [MaterialApp] 组件创建和配置的。你可以通过 [Navigator.of] 引用该 navigator。

[MaterialApp] 是设置这一切最简单的方式。[MaterialApp] 的 home 会成为 [Navigator] 栈底部的路由，也就是应用启动时你看到的内容。

```dart
void main() {
  runApp(const MaterialApp(home: MyAppHome()));
}
```

要在栈上压入一个新路由，你可以创建一个 [MaterialPageRoute] 实例，并传入一个 builder 函数来创建你想要出现在屏幕上的内容。例如：

```dart
Navigator.push(context, MaterialPageRoute<void>(
  builder: (BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('My Page')),
      body: Center(
        child: TextButton(
          child: const Text('POP'),
          onPressed: () {
            Navigator.pop(context);
          },
        ),
      ),
    );
  },
));
```

该路由使用 builder 函数而不是子组件来定义自己的组件，是因为它会在被压入和出栈的不同时机、不同 context 下被构建和重建。

如你所见，可以用 Navigator 的 pop 方法将新路由出栈，重新显示应用的主页：

```dart
Navigator.pop(context);
```

在带有 [Scaffold] 的路由中，通常没有必要专门提供一个用于出栈 Navigator 的组件，因为 Scaffold 会自动在其 AppBar 上添加一个"返回"按钮。按下该返回按钮会调用 [Navigator.pop]。在 Android 上，按下系统返回按钮也会做同样的事情。

### 使用具名的 navigator 路由

移动应用通常要管理大量路由，用名称来引用它们往往是最简单的方式。按照惯例，路由名称使用类似路径的结构（例如 '/a/b/c'）。应用主页路由默认命名为 '/'。

[MaterialApp] 可以用一个 [Map<String, WidgetBuilder>] 来创建，这个 Map 会把路由名称映射到用于创建它的 builder 函数。[MaterialApp] 会用这个 Map 来为其 navigator 的 [onGenerateRoute] 回调创建一个值。

```dart
void main() {
  runApp(MaterialApp(
    home: const MyAppHome(), // becomes the route named '/'
    routes: <String, WidgetBuilder> {
      '/a': (BuildContext context) => const MyPage(title: Text('page A')),
      '/b': (BuildContext context) => const MyPage(title: Text('page B')),
      '/c': (BuildContext context) => const MyPage(title: Text('page C')),
    },
  ));
}
```

要按名称显示一个路由：

```dart
Navigator.pushNamed(context, '/b');
```

### 路由可以返回一个值

当压入一个路由来向用户询问某个值时，该值可以通过 [pop] 方法的 result 参数返回。

压入路由的方法会返回一个 [Future]。当路由被出栈时，该 Future 会 resolve，且其值就是 [pop] 方法的 `result` 参数。

例如，如果我们想要求用户按下 'OK' 来确认某个操作，可以 `await` [Navigator.push] 的结果：

```dart
bool? value = await Navigator.push(context, MaterialPageRoute<bool>(
  builder: (BuildContext context) {
    return Center(
      child: GestureDetector(
        child: const Text('OK'),
        onTap: () { Navigator.pop(context, true); }
      ),
    );
  }
));
```

如果用户按下了 'OK'，那么 value 就会是 true。如果用户以其他方式退出了该路由，例如按下 Scaffold 的返回按钮，value 就会是 null。

当一个路由用于返回某个值时，该路由的类型参数必须与 [pop] 结果的类型相匹配。这就是为什么我们用的是 `MaterialPageRoute<bool>`，而不是 `MaterialPageRoute<void>` 或单纯的 `MaterialPageRoute`。（不过，如果你更倾向于不指定类型，那也没问题。）

### Popup 路由

路由不一定要遮盖整个屏幕。[PopupRoute] 会用一个 [ModalRoute.barrierColor] 覆盖屏幕，这个遮罩可以只是部分不透明，从而让当前屏幕透出来。Popup 路由是"模态"的，因为它们会阻挡下方组件的输入。

有一些函数可以创建并显示 popup 路由，例如 [showDialog]、[showMenu] 和 [showModalBottomSheet]。这些函数会像前面所述那样，返回它们所压入路由的 Future。调用者可以 await 这个返回值，从而在路由出栈时执行某个动作，或者获取该路由的值。

还有一些组件会创建 popup 路由，例如 [PopupMenuButton] 和 [DropdownButton]。这些组件在内部创建了 PopupRoute 的子类，并使用 Navigator 的 push 和 pop 方法来显示和关闭它们。

### 自定义路由

你可以创建自己的子类，继承自组件库中的某个路由类，例如 [PopupRoute]、[ModalRoute] 或 [PageRoute]，从而控制用于展示该路由的动画过渡效果、该路由模态遮罩的颜色和行为，以及路由的其他方面。

[PageRouteBuilder] 类使得以回调的形式定义自定义路由成为可能。下面是一个示例：当路由出现或消失时，让其子组件旋转并渐隐/渐显。这个路由和 popup 路由一样，因为指定了 `opaque: false`，所以不会遮盖整个屏幕。

```dart
Navigator.push(context, PageRouteBuilder<void>(
  opaque: false,
  pageBuilder: (BuildContext context, _, _) {
    return const Center(child: Text('My PageRoute'));
  },
  transitionsBuilder: (_, Animation<double> animation, _, Widget child) {
    return FadeTransition(
      opacity: animation,
      child: RotationTransition(
        turns: Tween<double>(begin: 0.5, end: 1.0).animate(animation),
        child: child,
      ),
    );
  }
));
```

该 page route 分为两部分构建："页面"和"过渡"。页面会成为传给 `transitionsBuilder` 函数的 child 的后代。通常页面只会被构建一次，因为它不依赖于自己的动画参数（在此示例中用 `_` 省略）。过渡效果则会在其持续期间的每一帧都被构建。

（在这个示例中，路由的返回类型使用了 `void`，因为它不返回任何值。）

### 嵌套 Navigator

一个应用可以使用不止一个 [Navigator]。将一个 [Navigator] 嵌套在另一个 [Navigator] 之下，可以用来创建一段"内部旅程"，例如标签页导航、用户注册、商店结账，或其他代表整个应用某个子部分的独立流程。

#### 示例

对于 iOS 应用来说，使用标签页导航、让每个标签页维护各自的导航历史，是一种标准做法。因此，每个标签页都拥有自己的 [Navigator]，从而形成一种"并行导航"。

除了标签页的并行导航之外，仍然可以启动完全覆盖标签页的全屏页面，例如引导流程或警告对话框。因此，必须存在一个位于标签页导航之上的"根" [Navigator]。因此，每个标签页的 [Navigator] 实际上都是嵌套在单一根 [Navigator] 之下的嵌套 [Navigator]。

在实践中，用于标签页导航的嵌套 [Navigator] 位于 [WidgetsApp] 和 [CupertinoTabView] 组件内部，不需要显式创建或管理。

{@tool sample}
下面的示例演示了如何使用嵌套 [Navigator] 来呈现一段独立的用户注册流程。

虽然这个示例使用了两个 [Navigator] 来演示嵌套 [Navigator]，但仅用一个 [Navigator] 也能得到类似的效果。

用 `flutter run --route=/signup` 运行此示例，会以注册流程而不是主页启动它。

** See code in examples/api/lib/widgets/navigator/navigator.0.dart **
{@end-tool}

[Navigator.of] 是基于给定 [BuildContext] 最近的祖先 [Navigator] 来操作的。请务必在预期的 [Navigator] 下方提供 [BuildContext]，尤其是在创建了嵌套 [Navigator] 的大型 `build` 方法中。[Builder] 组件可用于在组件子树中的所需位置获取 [BuildContext]。

### 查找所在的路由

在常见的模态路由场景中，可以在 build 方法内部使用 [ModalRoute.of] 获取所在的路由。要判断所在的路由是否是活跃路由（例如，以便在路由未激活时把控件调暗），可以检查返回路由上的 [Route.isCurrent] 属性。

## 状态恢复

如果提供了 [restorationScopeId]，并且被一个有效的 [RestorationScope] 包裹，[Navigator] 就会在状态恢复期间通过重新创建当前的 [Route] 历史栈、并恢复这些 [Route] 的内部状态来恢复自身的状态。不过，栈上并非所有 [Route] 都能被恢复：

- 如果提供了 [Page.restorationId]，基于页面的路由会恢复其状态。
- 通过经典命令式 API（[push]、[pushNamed] 等）添加的 [Route] 永远不能恢复其状态。
- 通过可恢复的命令式 API（[restorablePush]、[restorablePushNamed]，以及其他所有名称中带有 "restorable" 的命令式方法）添加的 [Route]，如果它下方直到（并包括）第一个基于页面的路由为止的所有路由都被恢复了，它就会恢复自己的状态。如果它下方没有基于页面的路由，那么只有当它下方所有路由都恢复了自身状态时，它才会恢复自己的状态。

如果某个 [Route] 被判定为可恢复，[Navigator] 会把它的 [Route.restorationScopeId] 设为一个非空值。路由可以用这个 ID 来存储和恢复自己的状态。举例来说，[ModalRoute] 就会用这个 ID 为其内容组件创建一个 [RestorationScope]。

## 构造函数

### new

```dart
const Navigator({
  Key? key,
  List<Page<dynamic>> pages = const <Page<dynamic>>[],
  PopPageCallback? onPopPage,
  String? initialRoute,
  RouteListFactory onGenerateInitialRoutes =
      Navigator.defaultGenerateInitialRoutes,
  RouteFactory? onGenerateRoute,
  RouteFactory? onUnknownRoute,
  TransitionDelegate<dynamic> transitionDelegate =
      const DefaultTransitionDelegate<dynamic>(),
  bool reportsRouteUpdateToEngine = false,
  Clip clipBehavior = Clip.hardEdge,
  List<NavigatorObserver> observers = const <NavigatorObserver>[],
  bool requestFocus = true,
  String? restorationScopeId,
  TraversalEdgeBehavior routeTraversalEdgeBehavior =
      kDefaultRouteTraversalEdgeBehavior,
  TraversalEdgeBehavior routeDirectionalTraversalEdgeBehavior =
      kDefaultRouteDirectionalTraversalEdgeBehavior,
  DidRemovePageCallback? onDidRemovePage,
})
```

创建一个维护基于栈的子组件历史记录的组件。

如果 [pages] 不为空，[onPopPage] 就不能为 null。

## 静态属性

### defaultRouteName

应用默认路由的名称。

另请参阅：

- [dart:ui.PlatformDispatcher.defaultRouteName]，它反映了应用启动时所使用的路由。

## 静态方法

### canPop

```dart
bool canPop(BuildContext context)
```

最紧密包裹给定 context 的 navigator 是否可以出栈。

{@template flutter.widgets.navigator.canPop}
初始路由无法从 navigator 中出栈，这意味着只有当出栈不会移除初始路由时，此函数才会返回 true。

如果作用域内没有 [Navigator]，则返回 false。

不考虑任何可能从外部阻止出栈的因素，例如 [PopEntry]。
{@endtemplate}

另请参阅：

- [Route.isFirst]，对于那些 [canPop] 返回 false 的路由，它会返回 true。

### defaultGenerateInitialRoutes

```dart
List<Route<dynamic>> defaultGenerateInitialRoutes(
  NavigatorState navigator,
  String initialRouteName,
)
```

将一个路由名称转换成一组 [Route] 对象。

这是 [onGenerateInitialRoutes] 的默认值，会在 [initialRoute] 不为 null 时使用。

如果这个字符串以 `/` 字符开头，并且内部有多个 `/` 字符，那么该字符串会按这些字符被拆分，从字符串开头到每个这样的字符为止的子字符串，会依次被用作要压入的路由。

例如，如果 `/stocks/HOOLI` 被用作 [initialRoute]，[Navigator] 就会在启动时依次压入以下路由：`/`、`/stocks`、`/stocks/HOOLI`。这既能实现深层链接，又能让应用保持可预测的路由历史。

### maybeOf

```dart
NavigatorState? maybeOf(
  BuildContext context, {
  bool rootNavigator = false,
})
```

来自最近一个包裹给定 context 的此类实例的 state（如果存在的话）。

典型用法如下：

```dart
NavigatorState? navigatorState = Navigator.maybeOf(context);
if (navigatorState != null) {
  navigatorState
    ..pop()
    ..pop()
    ..pushNamed('/settings');
}
```

如果 `rootNavigator` 被设为 true，则会改为返回最远一个此类实例的 state。这在需要把内容压入到所有后续 [Navigator] 实例之上时很有用。

如果 `context` 中没有祖先 [Navigator]，则返回 null。

此方法可能开销较大（它会遍历 element 树）。

### maybePop

```dart
Future<bool> maybePop(BuildContext context, [T? result])
```

查询当前路由的 [Route.popDisposition] getter 或 [Route.willPop] 方法，并据此采取相应行动，其结果可能会出栈该路由；返回该出栈请求是否应被视为已处理。

{@template flutter.widgets.navigator.maybePop}
如果 [RoutePopDisposition] 是 [RoutePopDisposition.pop]，就会调用 [pop] 方法，并且此方法返回 true，表明它已处理该出栈请求。

如果 [RoutePopDisposition] 是 [RoutePopDisposition.doNotPop]，此方法会返回 true，但除此之外不做任何事情。

如果 [RoutePopDisposition] 是 [RoutePopDisposition.bubble]，此方法会返回 false，调用方需要自行负责把该请求发送给包含它的作用域（例如通过关闭应用）。

此方法通常是针对用户发起的 [pop] 操作而被调用的。例如在 Android 上，它是由系统返回按钮的绑定调用的。

类型参数 `T` 是当前路由返回值的类型。（通常这是未知的，可以考虑指定为 `dynamic` 或 `Null`。）
{@endtemplate}

另请参阅：

- [Form]，它提供了一个 `onWillPop` 回调，使表单能够否决由应用返回按钮发起的 [pop] 操作。
- [ModalRoute]，它提供了一个 `scopedWillPopCallback`，可用于定义该路由的 `willPop` 方法。

### of

```dart
NavigatorState of(
  BuildContext context, {
  bool rootNavigator = false,
})
```

来自最近一个包裹给定 context 的此类实例的 state。

典型用法如下：

```dart
Navigator.of(context)
  ..pop()
  ..pop()
  ..pushNamed('/settings');
```

如果 `rootNavigator` 被设为 true，则会改为返回最远一个此类实例的 state。这在需要把内容压入到所有后续 [Navigator] 实例之上时很有用。

如果给定的 `context` 中没有 [Navigator]，此函数会在调试模式下抛出 [FlutterError]，并在发布模式下抛出异常。

此方法可能开销较大（它会遍历 element 树）。

### pop

```dart
void pop(BuildContext context, [T? result])
```

将最紧密包裹给定 context 的 navigator 上最顶层的路由出栈。

{@template flutter.widgets.navigator.pop}
首先会调用当前路由的 [Route.didPop] 方法。如果该方法返回 false，该路由就会保留在 [Navigator] 的历史记录中（这种情况下，预期该路由是出栈了某个内部状态，参阅例如 [LocalHistoryRoute]）。否则，以下描述均适用。

如果 `result` 不为 null，就会将其用作被出栈路由的结果；压入该路由时所返回的 future 会以 `result` 完成。像对话框或 popup 菜单这样的路由，通常用这种机制把用户选择的值返回给创建它们路由的组件。如果提供了 `result`，其类型必须与被出栈路由所属类的类型参数（`T`）匹配。

被出栈的路由及其下方的路由都会收到通知（参阅 [Route.didPop]、[Route.didComplete] 和 [Route.didPopNext]）。如果 [Navigator] 有任何 [Navigator.observers]，它们也会收到通知（参阅 [NavigatorObserver.didPop]）。

类型参数 `T` 是被出栈路由返回值的类型。

如果提供了 `result`，其类型必须与被出栈路由所属类的类型参数（`T`）匹配。
{@endtemplate}

{@tool snippet}

关闭一个路由的典型用法如下：

```dart
void _close() {
  Navigator.pop(context);
}
```

{@end-tool}

对话框可能会带着一个结果被关闭：

```dart
void _accept() {
  Navigator.pop(context, true); // dialog returns true
}
```

### popAndPushNamed

```dart
Future<T?> popAndPushNamed(
  BuildContext context,
  String routeName, {
  TO? result,
  Object? arguments,
})
```

将最紧密包裹给定 context 的 navigator 上的当前路由出栈，并压入一个具名路由取而代之。

{@template flutter.widgets.navigator.popAndPushNamed}
之前路由的出栈按照 [pop] 的方式处理。

新路由的名称会被传给 [Navigator.onGenerateRoute] 回调。返回的路由会被压入 navigator。

新路由、旧路由，以及旧路由下方的路由（如果有的话）都会收到通知（参阅 [Route.didPop]、[Route.didComplete]、[Route.didPopNext]、[Route.didPush] 和 [Route.didChangeNext]）。如果 [Navigator] 有任何 [Navigator.observers]，它们也会收到通知（参阅 [NavigatorObserver.didPop] 和 [NavigatorObserver.didPush]）。出栈和压入的动画是同时进行的，所以即使旧路由和新路由都不透明（参阅 [TransitionRoute.opaque]），下方的路由也可能会短暂可见。

当压入新路由时，当前路由内正在进行的手势会被取消。

类型参数 `T` 是新路由返回值的类型，`TO` 是旧路由返回值的类型。

要使用 [popAndPushNamed]，必须提供一个 [Navigator.onGenerateRoute] 回调。
{@endtemplate}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@macro flutter.widgets.Navigator.pushNamed}

{@tool snippet}

典型用法如下：

```dart
void _selectAccessibility() {
  Navigator.popAndPushNamed(context, '/settings/accessibility');
}
```

{@end-tool}

另请参阅：

- [restorablePopAndPushNamed]，它压入一个可以在状态恢复期间被恢复的新路由。

### popUntil

```dart
void popUntil(BuildContext context, RoutePredicate predicate)
```

在最紧密包裹给定 context 的 navigator 上，反复调用 [pop]，直到该谓词返回 true 为止。

{@template flutter.widgets.navigator.popUntil}
如果 [Route.willHandlePopInternally] 为 true，该谓词可能会被应用到同一个路由上不止一次。

要出栈直到某个具有特定名称的路由为止，可以使用从 [ModalRoute.withName] 返回的 [RoutePredicate]。

这些路由会以 null 作为它们的 `return` 值被关闭。

关于出栈路由的语义的更多细节，参阅 [pop]。
{@endtemplate}

{@tool snippet}

典型用法如下：

```dart
void _logout() {
  Navigator.popUntil(context, ModalRoute.withName('/login'));
}
```

{@end-tool}

### popUntilWithResult

```dart
void popUntilWithResult(
  BuildContext context,
  RoutePredicate predicate,
  T? result,
)
```

在最紧密包裹给定 context 的 navigator 上，反复调用 [pop]，直到该谓词返回 true 为止，并将 [result] 返回给最后一个被出栈的路由。

类型参数 `T` 是最后一个被出栈路由返回值的类型。

{@macro flutter.widgets.navigator.popUntil}

### push

```dart
Future<T?> push(BuildContext context, Route<T> route)
```

将给定的路由压入最紧密包裹给定 context 的 navigator。

{@template flutter.widgets.navigator.push}
新路由与之前的路由（如果有的话）都会收到通知（参阅 [Route.didPush] 和 [Route.didChangeNext]）。如果 [Navigator] 有任何 [Navigator.observers]，它们也会收到通知（参阅 [NavigatorObserver.didPush]）。

当压入新路由时，当前路由内正在进行的手势会被取消。

类型参数 `T` 是该路由返回值的类型。
{@endtemplate}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@tool snippet}

典型用法如下：

```dart
void _openMyPage() {
  Navigator.push<void>(
    context,
    MaterialPageRoute<void>(
      builder: (BuildContext context) => const MyPage(),
    ),
  );
}
```

{@end-tool}

另请参阅：

- [restorablePush]，它压入一个可以在状态恢复期间被恢复的路由。

### pushAndRemoveUntil

```dart
Future<T?> pushAndRemoveUntil(
  BuildContext context,
  Route<T> newRoute,
  RoutePredicate predicate,
)
```

将给定的路由压入最紧密包裹给定 context 的 navigator，然后移除之前的所有路由，直到 `predicate` 返回 true 为止。

{@template flutter.widgets.navigator.pushAndRemoveUntil}
如果 [Route.willHandlePopInternally] 为 true，该谓词可能会被应用到同一个路由上不止一次。

要移除路由直到某个具有特定名称的路由为止，可以使用从 [ModalRoute.withName] 返回的 [RoutePredicate]。

要移除被压入路由下方的所有路由，可以使用一个始终返回 false 的 [RoutePredicate]（例如 `(Route<dynamic> route) => false`）。

被移除的路由在移除时不会被完成，所以此方法不接受返回值参数。

新压入的路由及其前一个路由会收到 [Route.didPush] 的通知。移除完成后，新路由及其新的前一个路由（即最底层被移除路由下方的那个路由）会通过 [Route.didChangeNext] 收到通知。如果 [Navigator] 有任何 [Navigator.observers]，它们也会收到通知（参阅 [NavigatorObserver.didPush] 和 [NavigatorObserver.didRemove]）。一旦新路由完成动画，被移除的路由就会被销毁并收到通知，压入这些路由时所返回的 future 也会随之完成。

当压入新路由时，当前路由内正在进行的手势会被取消。

类型参数 `T` 是新路由返回值的类型。
{@endtemplate}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@tool snippet}

典型用法如下：

```dart
void _finishAccountCreation() {
  Navigator.pushAndRemoveUntil<void>(
    context,
    MaterialPageRoute<void>(builder: (BuildContext context) => const MyHomePage()),
    ModalRoute.withName('/'),
  );
}
```

{@end-tool}

另请参阅：

- [restorablePushAndRemoveUntil]，它压入一个可以在状态恢复期间被恢复的路由。

### pushNamed

```dart
Future<T?> pushNamed(
  BuildContext context,
  String routeName, {
  Object? arguments,
})
```

将一个具名路由压入最紧密包裹给定 context 的 navigator。

{@template flutter.widgets.navigator.pushNamed}
路由名称会被传给 [Navigator.onGenerateRoute] 回调。返回的路由会被压入 navigator。

新路由与之前的路由（如果有的话）都会收到通知（参阅 [Route.didPush] 和 [Route.didChangeNext]）。如果 [Navigator] 有任何 [Navigator.observers]，它们也会收到通知（参阅 [NavigatorObserver.didPush]）。

当压入新路由时，当前路由内正在进行的手势会被取消。

类型参数 `T` 是该路由返回值的类型。

要使用 [pushNamed]，必须提供一个 [Navigator.onGenerateRoute] 回调。
{@endtemplate}

{@template flutter.widgets.navigator.pushNamed.returnValue}
返回一个 [Future]，当被压入的路由从 navigator 出栈时，它会以传给 [pop] 的 `result` 值完成。
{@endtemplate}

{@template flutter.widgets.Navigator.pushNamed}
提供的 `arguments` 会通过 [RouteSettings.arguments] 传给被压入的路由。任何对象都可以作为 `arguments` 传入（例如 [String]、[int]，或自定义 `MyRouteArguments` 类的实例）。通常会用 [Map] 来传递键值对。

`arguments` 可以在 [Navigator.onGenerateRoute] 或 [Navigator.onUnknownRoute] 中用于构造该路由。
{@endtemplate}

{@tool snippet}

典型用法如下：

```dart
void _didPushButton() {
  Navigator.pushNamed(context, '/settings');
}
```

{@end-tool}

{@tool snippet}

下面的示例展示了如何向路由传递额外的 `arguments`：

```dart
void _showBerlinWeather() {
  Navigator.pushNamed(
    context,
    '/weather',
    arguments: <String, String>{
      'city': 'Berlin',
      'country': 'Germany',
    },
  );
}
```

{@end-tool}

{@tool snippet}

下面的示例展示了如何向路由传递一个自定义 Object：

```dart
class WeatherRouteArguments {
  WeatherRouteArguments({ required this.city, required this.country });
  final String city;
  final String country;

  bool get isGermanCapital {
    return country == 'Germany' && city == 'Berlin';
  }
}

void _showWeather() {
  Navigator.pushNamed(
    context,
    '/weather',
    arguments: WeatherRouteArguments(city: 'Berlin', country: 'Germany'),
  );
}
```

{@end-tool}

另请参阅：

- [restorablePushNamed]，它压入一个可以在状态恢复期间被恢复的路由。

### pushNamedAndRemoveUntil

```dart
Future<T?> pushNamedAndRemoveUntil(
  BuildContext context,
  String newRouteName,
  RoutePredicate predicate, {
  Object? arguments,
})
```

将具有给定名称的路由压入最紧密包裹给定 context 的 navigator，然后移除之前的所有路由，直到 `predicate` 返回 true 为止。

{@template flutter.widgets.navigator.pushNamedAndRemoveUntil}
如果 [Route.willHandlePopInternally] 为 true，该谓词可能会被应用到同一个路由上不止一次。

要移除路由直到某个具有特定名称的路由为止，可以使用从 [ModalRoute.withName] 返回的 [RoutePredicate]。

要移除被压入路由下方的所有路由，可以使用一个始终返回 false 的 [RoutePredicate]（例如 `(Route<dynamic> route) => false`）。

被移除的路由在移除时不会被完成，所以此方法不接受返回值参数。

新路由的名称（`routeName`）会被传给 [Navigator.onGenerateRoute] 回调。返回的路由会被压入 navigator。

新路由，以及最底层被移除路由下方的那个路由（它会成为新路由下方的路由）都会收到通知（参阅 [Route.didPush] 和 [Route.didChangeNext]）。如果 [Navigator] 有任何 [Navigator.observers]，它们也会收到通知（参阅 [NavigatorObserver.didPush] 和 [NavigatorObserver.didRemove]）。一旦新路由完成动画，被移除的路由就会被销毁，压入这些路由时所返回的 future 也会随之完成。

当压入新路由时，当前路由内正在进行的手势会被取消。

类型参数 `T` 是新路由返回值的类型。

要使用 [pushNamedAndRemoveUntil]，必须提供一个 [Navigator.onGenerateRoute] 回调。
{@endtemplate}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@macro flutter.widgets.Navigator.pushNamed}

{@tool snippet}

典型用法如下：

```dart
void _resetToCalendar() {
  Navigator.pushNamedAndRemoveUntil(context, '/calendar', ModalRoute.withName('/'));
}
```

{@end-tool}

另请参阅：

- [restorablePushNamedAndRemoveUntil]，它压入一个可以在状态恢复期间被恢复的新路由。

### pushReplacement

```dart
Future<T?> pushReplacement(
  BuildContext context,
  Route<T> newRoute, {
  TO? result,
})
```

通过压入给定的路由，替换最紧密包裹给定 context 的 navigator 的当前路由，并在新路由完成入场动画后销毁之前的路由。

{@template flutter.widgets.navigator.pushReplacement}
如果 `result` 不为 null，就会将其用作被移除路由的结果；压入该旧路由时所返回的 future 会以 `result` 完成。像对话框或 popup 菜单这样的路由，通常用这种机制把用户选择的值返回给创建它们路由的组件。如果提供了 `result`，其类型必须与旧路由所属类的类型参数（`TO`）匹配。

新路由及被移除路由下方的路由都会收到通知（参阅 [Route.didPush] 和 [Route.didChangeNext]）。如果 [Navigator] 有任何 [Navigator.observers]，它们也会收到通知（参阅 [NavigatorObserver.didReplace]）。一旦新路由完成动画，被移除的路由就会收到通知（参阅 [Route.didComplete]）。

当压入新路由时，当前路由内正在进行的手势会被取消。

类型参数 `T` 是新路由返回值的类型，`TO` 是旧路由返回值的类型。
{@endtemplate}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@tool snippet}

典型用法如下：

```dart
void _completeLogin() {
  Navigator.pushReplacement<void, void>(
    context,
    MaterialPageRoute<void>(
      builder: (BuildContext context) => const MyHomePage(),
    ),
  );
}
```

{@end-tool}

另请参阅：

- [restorablePushReplacement]，它压入一个可以在状态恢复期间被恢复的替换路由。

### pushReplacementNamed

```dart
Future<T?> pushReplacementNamed(
  BuildContext context,
  String routeName, {
  TO? result,
  Object? arguments,
})
```

通过压入名为 [routeName] 的路由，替换最紧密包裹给定 context 的 navigator 的当前路由，并在新路由完成入场动画后销毁之前的路由。

{@template flutter.widgets.navigator.pushReplacementNamed}
如果 `result` 不为 null，就会将其用作被移除路由的结果；压入该旧路由时所返回的 future 会以 `result` 完成。像对话框或 popup 菜单这样的路由，通常用这种机制把用户选择的值返回给创建它们路由的组件。如果提供了 `result`，其类型必须与旧路由所属类的类型参数（`TO`）匹配。

路由名称会被传给 [Navigator.onGenerateRoute] 回调。返回的路由会被压入 navigator。

新路由及被移除路由下方的路由都会收到通知（参阅 [Route.didPush] 和 [Route.didChangeNext]）。如果 [Navigator] 有任何 [Navigator.observers]，它们也会收到通知（参阅 [NavigatorObserver.didReplace]）。一旦新路由完成动画，被移除的路由就会收到通知（参阅 [Route.didComplete]）。被移除路由的退出动画不会运行（关于会为被移除路由执行动画的变体，参阅 [popAndPushNamed]）。

当压入新路由时，当前路由内正在进行的手势会被取消。

类型参数 `T` 是新路由返回值的类型，`TO` 是旧路由返回值的类型。

要使用 [pushReplacementNamed]，必须提供一个 [Navigator.onGenerateRoute] 回调。
{@endtemplate}

{@macro flutter.widgets.navigator.pushNamed.returnValue}

{@macro flutter.widgets.Navigator.pushNamed}

{@tool snippet}

典型用法如下：

```dart
void _switchToBrightness() {
  Navigator.pushReplacementNamed(context, '/settings/brightness');
}
```

{@end-tool}

另请参阅：

- [restorablePushReplacementNamed]，它压入一个可以在状态恢复期间被恢复的替换路由。

### removeRoute

```dart
void removeRoute(BuildContext context, Route<T> route, [T? result])
```

立即将 `route` 从最紧密包裹给定 context 的 navigator 中移除，并对其调用 [Route.dispose]。

{@template flutter.widgets.navigator.removeRoute}
调用此方法不会运行任何动画。

被移除路由的上下方路由都会收到通知（参阅 [Route.didChangeNext] 和 [Route.didChangePrevious]）。如果 [Navigator] 有任何 [Navigator.observers]，它们也会收到通知（参阅 [NavigatorObserver.didRemove]）。被移除的路由会被销毁，其 future 也会完成。

给定的 `route` 必须处于历史记录中；否则此方法会抛出异常。

如果 `result` 不为 null，就会将其用作被移除路由的结果；压入该路由时所返回的 future 会以 `result` 完成。如果提供了 `result`，其类型必须与被出栈路由所属类的类型参数（`T`）匹配。

类型参数 `T` 是被出栈路由返回值的类型。

如果提供了 `result`，其类型必须与被移除路由所属类的类型参数（`T`）匹配。

当前路由内正在进行的手势会被取消。
{@endtemplate}

例如，此方法可用于在屏幕方向变化时立即关闭当前显示的下拉菜单。

### removeRouteBelow

```dart
void removeRouteBelow(
  BuildContext context,
  Route<T> anchorRoute, [
  T? result,
])
```

立即从最紧密包裹给定 context 的 navigator 中移除一个路由，并对其调用 [Route.dispose]。要移除的路由是给定 `anchorRoute` 下方的那个路由。

{@template flutter.widgets.navigator.removeRouteBelow}
调用此方法不会运行任何动画。

被移除路由的上下方路由都会收到通知（参阅 [Route.didChangeNext] 和 [Route.didChangePrevious]）。如果 [Navigator] 有任何 [Navigator.observers]，它们也会收到通知（参阅 [NavigatorObserver.didRemove]）。被移除的路由会被销毁，其 future 也会完成。

给定的 `anchorRoute` 必须处于历史记录中，并且其下方必须存在一个路由；否则此方法会抛出异常。

如果 `result` 不为 null，就会将其用作被移除路由的结果；压入该路由时所返回的 future 会以 `result` 完成。如果提供了 `result`，其类型必须与被出栈路由所属类的类型参数（`T`）匹配。

类型参数 `T` 是被出栈路由返回值的类型。

如果提供了 `result`，其类型必须与被移除路由所属类的类型参数（`T`）匹配。

当前路由内正在进行的手势会被取消。
{@endtemplate}

### replace

```dart
void replace(
  BuildContext context, {
  required Route<dynamic> oldRoute,
  required Route<T> newRoute,
})
```

用一个新路由替换最紧密包裹给定 context 的 navigator 上的某个路由。

{@template flutter.widgets.navigator.replace}
旧路由此时不能处于可见状态，因为此方法会跳过动画，如果旧路由可见，移除操作就会显得很突兀。要替换最顶层的路由，可以考虑改用 [pushReplacement]——它*确实*会为新路由播放动画，并延迟移除旧路由，直到新路由完成动画为止。

被移除的路由会被移除，并以 `null` 值完成。

新路由、新路由下方的路由（如果有的话），以及新路由上方的路由，都会收到通知（参阅 [Route.didReplace]、[Route.didChangeNext] 和 [Route.didChangePrevious]）。如果 [Navigator] 有任何 [Navigator.observers]，它们也会收到通知（参阅 [NavigatorObserver.didReplace]）。被移除的路由会被销毁，其 future 也会完成。

在构建非线性用户体验时，此方法可以与 [removeRouteBelow] 结合使用，会很有帮助。

类型参数 `T` 是新路由返回值的类型。
{@endtemplate}

另请参阅：

- [replaceRouteBelow]，作用相同，但通过引用要移除路由上方的那个路由来确定要移除的路由，而不是直接指定。
- [restorableReplace]，它添加一个可以在状态恢复期间被恢复的替换路由。

### replaceRouteBelow

```dart
void replaceRouteBelow(
  BuildContext context, {
  required Route<dynamic> anchorRoute,
  required Route<T> newRoute,
})
```

用一个新路由替换最紧密包裹给定 context 的 navigator 上的某个路由。要被替换的路由是给定 `anchorRoute` 下方的那个路由。

{@template flutter.widgets.navigator.replaceRouteBelow}
旧路由此时不能处于可见状态，因为此方法会跳过动画，如果旧路由可见，移除操作就会显得很突兀。要替换最顶层的路由，可以考虑改用 [pushReplacement]——它*确实*会为新路由播放动画，并延迟移除旧路由，直到新路由完成动画为止。

被移除的路由会被移除，并以 `null` 值完成。

新路由、新路由下方的路由（如果有的话），以及新路由上方的路由，都会收到通知（参阅 [Route.didReplace]、[Route.didChangeNext] 和 [Route.didChangePrevious]）。如果 [Navigator] 有任何 [Navigator.observers]，它们也会收到通知（参阅 [NavigatorObserver.didReplace]）。被移除的路由会被销毁，其 future 也会完成。

类型参数 `T` 是新路由返回值的类型。
{@endtemplate}

另请参阅：

- [replace]，作用相同，但直接指定要移除的路由。
- [restorableReplaceRouteBelow]，它添加一个可以在状态恢复期间被恢复的替换路由。

### restorablePopAndPushNamed

```dart
String restorablePopAndPushNamed(
  BuildContext context,
  String routeName, {
  TO? result,
  Object? arguments,
})
```

将最紧密包裹给定 context 的 navigator 上的当前路由出栈，并压入一个具名路由取而代之。

{@template flutter.widgets.navigator.restorablePopAndPushNamed}
与通过 [popAndPushNamed] 压入的 [Route] 不同，通过此方法压入的 [Route] 会依照 [Navigator] "状态恢复" 一节中列出的规则，在状态恢复期间被恢复。
{@endtemplate}

{@macro flutter.widgets.navigator.popAndPushNamed}

{@macro flutter.widgets.Navigator.restorablePushNamed.arguments}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool snippet}

典型用法如下：

```dart
void _selectNetwork() {
  Navigator.restorablePopAndPushNamed(context, '/settings/network');
}
```

{@end-tool}

### restorablePush

```dart
String restorablePush(
  BuildContext context,
  RestorableRouteBuilder<T> routeBuilder, {
  Object? arguments,
})
```

将一个新路由压入最紧密包裹给定 context 的 navigator。

{@template flutter.widgets.navigator.restorablePush}
与通过 [push] 压入的 [Route] 不同，通过此方法压入的 [Route] 会依照 [Navigator] "状态恢复" 一节中列出的规则，在状态恢复期间被恢复。
{@endtemplate}

{@macro flutter.widgets.navigator.push}

{@template flutter.widgets.Navigator.restorablePush}
此方法接受一个 [RestorableRouteBuilder] 作为参数，它必须是标注了 `@pragma('vm:entry-point')` 的*静态*函数。它必须实例化并返回一个将被添加到 navigator 的新 [Route] 对象。提供的 `arguments` 对象会被传给 `routeBuilder`。navigator 会在状态恢复期间再次调用这个静态的 `routeBuilder` 函数，以重新创建该路由对象。

任何能通过 [StandardMessageCodec] 序列化的对象都可以作为 `arguments` 传入。通常会用 Map 来传递键值对。
{@endtemplate}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool dartpad}
典型用法如下：

** See code in examples/api/lib/widgets/navigator/navigator.restorable_push.0.dart **
{@end-tool}

### restorablePushAndRemoveUntil

```dart
String restorablePushAndRemoveUntil(
  BuildContext context,
  RestorableRouteBuilder<T> newRouteBuilder,
  RoutePredicate predicate, {
  Object? arguments,
})
```

将一个新路由压入最紧密包裹给定 context 的 navigator，然后移除之前的所有路由，直到 `predicate` 返回 true 为止。

{@template flutter.widgets.navigator.restorablePushAndRemoveUntil}
与通过 [pushAndRemoveUntil] 压入的 [Route] 不同，通过此方法压入的 [Route] 会依照 [Navigator] "状态恢复" 一节中列出的规则，在状态恢复期间被恢复。
{@endtemplate}

{@macro flutter.widgets.navigator.pushAndRemoveUntil}

{@macro flutter.widgets.Navigator.restorablePush}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool dartpad}
典型用法如下：

** See code in examples/api/lib/widgets/navigator/navigator.restorable_push_and_remove_until.0.dart **
{@end-tool}

### restorablePushNamed

```dart
String restorablePushNamed(
  BuildContext context,
  String routeName, {
  Object? arguments,
})
```

将一个具名路由压入最紧密包裹给定 context 的 navigator。

{@template flutter.widgets.navigator.restorablePushNamed}
与通过 [pushNamed] 压入的 [Route] 不同，通过此方法压入的 [Route] 会依照 [Navigator] "状态恢复" 一节中列出的规则，在状态恢复期间被恢复。
{@endtemplate}

{@macro flutter.widgets.navigator.pushNamed}

{@template flutter.widgets.Navigator.restorablePushNamed.arguments}
提供的 `arguments` 会通过 [RouteSettings.arguments] 传给被压入的路由。任何能通过 [StandardMessageCodec] 序列化的对象都可以作为 `arguments` 传入。通常会用 Map 来传递键值对。

这些 arguments 可以在 [Navigator.onGenerateRoute] 或 [Navigator.onUnknownRoute] 中用于构造该路由。
{@endtemplate}

{@template flutter.widgets.Navigator.restorablePushNamed.returnValue}
此方法会为被压入的路由返回一个不透明 ID，[RestorableRouteFuture] 可以用它来获取被添加到 navigator 的实际 [Route] 对象及其返回值。如果你不关心该路由对象或其返回值，可以忽略此方法的返回值。
{@endtemplate}

{@tool snippet}

典型用法如下：

```dart
void _showParisWeather() {
  Navigator.restorablePushNamed(
    context,
    '/weather',
    arguments: <String, String>{
      'city': 'Paris',
      'country': 'France',
    },
  );
}
```

{@end-tool}

### restorablePushNamedAndRemoveUntil

```dart
String restorablePushNamedAndRemoveUntil(
  BuildContext context,
  String newRouteName,
  RoutePredicate predicate, {
  Object? arguments,
})
```

将具有给定名称的路由压入最紧密包裹给定 context 的 navigator，然后移除之前的所有路由，直到 `predicate` 返回 true 为止。

{@template flutter.widgets.navigator.restorablePushNamedAndRemoveUntil}
与通过 [pushNamedAndRemoveUntil] 压入的 [Route] 不同，通过此方法压入的 [Route] 会依照 [Navigator] "状态恢复" 一节中列出的规则，在状态恢复期间被恢复。
{@endtemplate}

{@macro flutter.widgets.navigator.pushNamedAndRemoveUntil}

{@macro flutter.widgets.Navigator.restorablePushNamed.arguments}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool snippet}

典型用法如下：

```dart
void _resetToOverview() {
  Navigator.restorablePushNamedAndRemoveUntil(context, '/overview', ModalRoute.withName('/'));
}
```

{@end-tool}

### restorablePushReplacement

```dart
String restorablePushReplacement(
  BuildContext context,
  RestorableRouteBuilder<T> routeBuilder, {
  TO? result,
  Object? arguments,
})
```

通过压入一个新路由，替换最紧密包裹给定 context 的 navigator 的当前路由，并在新路由完成入场动画后销毁之前的路由。

{@template flutter.widgets.navigator.restorablePushReplacement}
与通过 [pushReplacement] 压入的 [Route] 不同，通过此方法压入的 [Route] 会依照 [Navigator] "状态恢复" 一节中列出的规则，在状态恢复期间被恢复。
{@endtemplate}

{@macro flutter.widgets.navigator.pushReplacement}

{@macro flutter.widgets.Navigator.restorablePush}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool dartpad}
典型用法如下：

** See code in examples/api/lib/widgets/navigator/navigator.restorable_push_replacement.0.dart **
{@end-tool}

### restorablePushReplacementNamed

```dart
String restorablePushReplacementNamed(
  BuildContext context,
  String routeName, {
  TO? result,
  Object? arguments,
})
```

通过压入名为 [routeName] 的路由，替换最紧密包裹给定 context 的 navigator 的当前路由，并在新路由完成入场动画后销毁之前的路由。

{@template flutter.widgets.navigator.restorablePushReplacementNamed}
与通过 [pushReplacementNamed] 压入的 [Route] 不同，通过此方法压入的 [Route] 会依照 [Navigator] "状态恢复" 一节中列出的规则，在状态恢复期间被恢复。
{@endtemplate}

{@macro flutter.widgets.navigator.pushReplacementNamed}

{@macro flutter.widgets.Navigator.restorablePushNamed.arguments}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

{@tool snippet}

典型用法如下：

```dart
void _switchToAudioVolume() {
  Navigator.restorablePushReplacementNamed(context, '/settings/volume');
}
```

{@end-tool}

### restorableReplace

```dart
String restorableReplace(
  BuildContext context, {
  required Route<dynamic> oldRoute,
  required RestorableRouteBuilder<T> newRouteBuilder,
  Object? arguments,
})
```

用一个新路由替换最紧密包裹给定 context 的 navigator 上的某个路由。

{@template flutter.widgets.navigator.restorableReplace}
与通过 [replace] 添加的 [Route] 不同，通过此方法添加的 [Route] 会依照 [Navigator] "状态恢复" 一节中列出的规则，在状态恢复期间被恢复。
{@endtemplate}

{@macro flutter.widgets.navigator.replace}

{@macro flutter.widgets.Navigator.restorablePush}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

### restorableReplaceRouteBelow

```dart
String restorableReplaceRouteBelow(
  BuildContext context, {
  required Route<dynamic> anchorRoute,
  required RestorableRouteBuilder<T> newRouteBuilder,
  Object? arguments,
})
```

用一个新路由替换最紧密包裹给定 context 的 navigator 上的某个路由。要被替换的路由是给定 `anchorRoute` 下方的那个路由。

{@template flutter.widgets.navigator.restorableReplaceRouteBelow}
与通过 [restorableReplaceRouteBelow] 添加的 [Route] 不同，通过此方法添加的 [Route] 会依照 [Navigator] "状态恢复" 一节中列出的规则，在状态恢复期间被恢复。
{@endtemplate}

{@macro flutter.widgets.navigator.replaceRouteBelow}

{@macro flutter.widgets.Navigator.restorablePush}

{@macro flutter.widgets.Navigator.restorablePushNamed.returnValue}

## 实例属性

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

在不需要裁剪的情况下，可以考虑将此属性设为 [Clip.none]。

默认为 [Clip.hardEdge]。

### initialRoute

要显示的第一个路由的名称。

默认为 [Navigator.defaultRouteName]。

该值会根据 [onGenerateInitialRoutes] 来解释，其默认值为 [defaultGenerateInitialRoutes]。

更改 [initialRoute] 不会产生任何效果，因为它只控制*初始*路由。要在应用运行期间更改路由，请使用此类上的静态函数，例如 [push] 或 [replace]。

### observers

此 navigator 的观察者列表。

### onDidRemovePage

当与给定 [Page] 关联的 [Route] 已从 Navigator 中移除时调用。

这可能发生在该路由通过 [Navigator.pop]、[Navigator.pushReplacement] 或类似方法被移除或完成时。

此回调负责把给定的页面从 [pages] 列表中移除。

[Navigator] 组件应当用一个不包含给定页面 [Page] 的 [pages] 列表来重建。下次 [pages] 列表更新时，如果给定的 [Page] 仍然存在，它就会被当作要显示的新页面处理。

### onGenerateInitialRoutes

当组件被创建、且 [initialRoute] 不为 null 时，调用此方法来生成初始的 [Route] 对象列表。

默认为 [defaultGenerateInitialRoutes]。

[NavigatorState] 和 [initialRoute] 会被传给此回调。该回调必须返回一个 [Route] 对象列表，用来对历史记录进行初始填充。

在解析 initialRoute 时，如果有任何可能包含复杂字符的情况，最好使用 [characters](https://pub.dev/packages/characters) API。这能确保扩展字形簇和代理对被代码当作单个字符处理，就像它们在用户看来那样。例如，字符串 "👨‍👩‍👦" 在用户看来是单个字符，`string.characters.length` 直观地返回 1；但另一方面，`string.length` 返回 8，`string.runes.length` 返回 5！

### onGenerateRoute

调用此方法来为给定的 [RouteSettings] 生成一个路由。

### onPopPage

此属性已废弃，被 [onDidRemovePage] 取代。

当调用 [pop]、但当前 [Route] 对应 [pages] 列表中的某个 [Page] 时调用。

`result` 参数是该路由要用来完成的值（例如从对话框返回的值）。

此回调负责调用 [Route.didPop]，并返回此次出栈是否成功。

[Navigator] 组件应当用一个不包含给定 [Route] 对应的 [Page] 的 [pages] 列表来重建。下次 [pages] 列表更新时，如果这个 [Route] 对应的 [Page] 仍然存在，它就会被当作要显示的新路由处理。

### onUnknownRoute

当 [onGenerateRoute] 未能生成路由时调用。

此回调通常用于错误处理。例如，此回调可能总是生成一个描述未找到路由的"未找到"页面。

未知路由既可能源于应用内部的错误，也可能源于外部请求压入路由，比如来自 Android intent 的请求。

### pages

用于填充历史记录的页面列表。

页面会用 [Page.createRoute] 转换为路由，其方式类似于 [Widget] 通过 [Widget.createElement]（以及 [StatefulWidget.createState] 或 [RenderObjectWidget.createRenderObject]）被转换为 [Element]（及 [State] 或 [RenderObject]）。

当此列表更新时，新列表会与之前的列表进行比较，并据此更新路由集合。

有些 [Route] 并不对应 [Page] 对象，也就是那些通过 [Navigator] API（[push] 及类似方法）添加到历史记录中的路由。不对应 [Page] 对象的 [Route] 被称为无页面路由，它会依附于历史记录中位于其下方、*确实*对应某个 [Page] 对象的 [Route]。

被添加或移除的页面可能会带有由 [transitionDelegate] 控制的动画。如果某个被移除的页面上曾用 [push] 及类似方法压入过其他无页面路由，这些无页面路由也会根据 [transitionDelegate] 的决定，带或不带动画地被移除。

要使用此 API，还必须提供一个 [onPopPage] 回调，以便在某个页面被出栈时正确清理此列表。

如果组件首次创建时 [initialRoute] 不为 null，那么 [onGenerateInitialRoutes] 就会被用来生成位于初始历史记录中 [pages] 所对应路由之上的路由。

### reportsRouteUpdateToEngine

当最顶层路由发生变化时，此 navigator 是否应该向引擎报告路由更新消息。

如果此属性被设为 true，当此 navigator 检测到最顶层路由发生变化时，会自动向引擎发送路由更新消息。Web 引擎会用这些消息来更新浏览器的 URL 栏。

如果在 [Navigator] 首次创建时此属性就被设为 true，就会通过 [SystemNavigator.selectSingleEntryHistory] 请求单条目历史模式。这意味着此属性不应该与 [Router]（包括在 [MaterialApp.router] 中使用时）搭配使用的 [PlatformRouteInformationProvider] 同时使用。

如果组件树中有多个 navigator，最多只能有一个将此属性设为 true（通常是从 [WidgetsApp] 创建的最顶层那个）。否则，Web 引擎可能会从不同的 navigator 收到多条路由更新消息，导致无法正确更新 URL 栏。

默认为 false。

### requestFocus

当新路由被压入 navigator 时，该 navigator 及其新的最顶层路由是否应该请求获取焦点。

如果最顶层路由上设置了 [Route.requestFocus]，它会优先于此值生效。

默认为 true。

### restorationScopeId

用于保存和恢复 navigator 状态（包括其历史记录）的恢复 ID。

{@template flutter.widgets.navigator.restorationScopeId}
如果提供了恢复 ID，navigator 就会持久化其内部状态（包括路由历史记录，以及路由的可恢复状态），并在状态恢复期间恢复它。

如果未提供恢复 ID，路由历史栈就不会被恢复，各个路由的状态恢复功能也会被禁用。

该状态会被持久化在从周围的 [RestorationScope] 中用提供的恢复 ID 申领的 [RestorationBucket] 内。在该 bucket 中，[Navigator] 还会为其子级（各个 [Route]）创建一个新的 [RestorationScope]。

另请参阅：

- [RestorationManager]，其中解释了 Flutter 中状态恢复的工作原理。
- [RestorationMixin]，其中包含一个可运行的代码示例，展示了 Flutter 中的状态恢复。
- [Navigator]，其中在"状态恢复"标题下解释了 navigator 是如何以及在什么条件下恢复其状态的。
- [Navigator.restorablePush]，其中包含一个示例，展示了如何向 navigator 压入一个可恢复的路由。
  {@endtemplate}

### routeDirectionalTraversalEdgeBehavior

控制焦点在定义路由内组件焦点遍历顺序的焦点作用域中，越过第一项和最后一项时的定向转移方式。

{@macro flutter.widgets.navigator.routeTraversalEdgeBehavior}

### routeTraversalEdgeBehavior

控制焦点在定义路由内组件焦点遍历顺序的焦点作用域中，越过第一项和最后一项时的转移方式。

{@template flutter.widgets.navigator.routeTraversalEdgeBehavior}
安装在应用顶层的路由内部的焦点，会影响应用相对于其周围平台内容的行为方式。例如在 Web 上，应用至少会被浏览器 UI（如地址栏、浏览器标签页等）包围。用户应该能够使用常规的焦点快捷键到达浏览器 UI。类似地，如果应用被嵌入在一个 `<iframe>` 或某个自定义元素内部，它也应该能够参与到整体的焦点遍历中，包括那些并非由 Flutter 渲染的元素。
{@endtemplate}

### transitionDelegate

在 [pages] 更新期间，用于决定路由如何过渡进入或离开屏幕的委托。

默认为 [DefaultTransitionDelegate]。
