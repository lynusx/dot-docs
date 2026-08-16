---
title: Router
slug: Router-class
---

应用中用于打开和关闭页面的分发器。

此组件监听来自操作系统的路由信息（例如应用启动时提供的初始路由、收到 intent 时获得的新路由，或用户按下系统返回按钮的通知），将路由信息解析为类型为 `T` 的数据，然后把该数据转换为 [Page] 对象，传给 [Navigator]。

这一过程的每个环节都可以按需重写和配置。

可以重写 [routeInformationProvider] 来改变路由名称的获取方式。[Router] 首次创建时，[RouteInformationProvider.value] 会被用作初始路由。此后 [RouteInformationProvider] 对其监听器发出的通知，都会被视为路由信息已发生变化的通知。

可以重写 [backButtonDispatcher] 来改变返回按钮通知的接收方式。它必须是一个 [BackButtonDispatcher]——一个可以注册回调的对象，并且可以链式串联，使返回按钮的点击被委托给下级路由器处理。当用户尝试关闭当前路由（通过按下系统返回按钮）时，这些回调会被调用；[Router] 会确保在此回调被调用时，将消息传给 [routerDelegate]，并把结果返回给 [backButtonDispatcher]。有些平台没有返回按钮（例如 iOS 和桌面平台），在这些平台上此通知永远不会被发送。通常，根路由器（root router）的 [backButtonDispatcher] 是 [RootBackButtonDispatcher] 的一个实例，它使用 [WidgetsBindingObserver] 监听来自 [SystemChannels.navigation] 的 `popRoute` 通知。嵌套的 [Router] 通常使用 [ChildBackButtonDispatcher]，必须为其提供其祖先 [Router] 的 [BackButtonDispatcher]（可通过 [Router.of] 获取）。

可以重写 [routeInformationParser] 来改变从 [routeInformationProvider] 获得的名称的解析方式。它必须实现 [RouteInformationParser] 接口，并与 [Router] 本身使用相同的类型参数进行特化。这个类型 `T` 代表 [routeInformationParser] 将要生成的数据类型。

可以重写 [routerDelegate] 来改变对 [routeInformationParser] 输出结果的解释方式。它必须实现 [RouterDelegate] 接口，同样以 `T` 特化；它以来自 [routeInformationParser] 的数据（类型为 `T`）作为输入，并负责提供一个要插入组件树中的导航组件。[RouterDelegate] 接口同时也是 [Listenable]，其通知意味着 [Router] 需要重建。

## Concerns regarding asynchrony（关于异步的注意事项）

部分 API（尤其是涉及 [RouteInformationParser] 和 [RouterDelegate] 的那些）是异步的。

在开发实现这些 API 的对象时，如果工作可以完全同步完成，可以考虑让相关方法返回的 future 使用 [SynchronousFuture]。这样可以让 [Router] 以完全同步的方式推进，从而消除许多复杂情况。

不过，使用异步计算完全合理，该 API 也是为支持异步而设计的。例如，也许在展示某个路由之前需要先加载一组图片；在 [RouterDelegate.setNewRoutePath] 返回之前等待这些图片加载完成，就是处理这种情况的合理做法。

当一个异步操作正在进行、而又要开始一个新操作时，具体行为取决于确切的情况，规则如下：

如果正在进行的操作是 [routeInformationParser] 正在解析一条新的路由信息：该操作的结果（如果它最终完成）将被丢弃。

如果正在进行的操作是 [routerDelegate] 正在处理一个弹出（pop）请求：之前那个弹出操作会立即以 "false" 完成，表示之前的弹出未被处理（这可能导致应用关闭）。

如果正在进行的操作是 [routerDelegate] 正在处理初始路由或被推送的路由，结果取决于新的操作。如果新操作是一个弹出请求，那么原操作的结果（如果它最终完成）将被丢弃。但如果新操作是一个推送请求，则会请求 [routeInformationParser] 开始解析，只有当解析在原 [routerDelegate] 请求完成之前完成时，原请求的结果才会被丢弃。

如果 [Router] 组件的代理身份在异步操作进行期间发生变化，为简化处理，所有正在进行的异步操作的结果都会被丢弃。通常认为这些代理在 [Router] 的生命周期内发生变化是不常见的情况。

如果 [Router] 本身在异步操作进行期间被销毁，所有正在进行的异步操作的结果同样会被丢弃。

对于上述任何情况的发生，都不会向 [routeInformationParser] 或 [routerDelegate] 提供明确的信号，因此强烈建议 [RouteInformationParser] 和 [RouterDelegate] 的实现不要执行大量计算。

## Application architectural design（应用架构设计）

一个应用可以拥有零个、一个或多个 [Router] 组件，取决于其需求。

如果应用只有一个"屏幕"，或者 [Navigator] 提供的功能已经足够，那么应用可能不需要任何 [Router] 组件。这在桌面应用中很常见，其中的下级"屏幕"是用不同的窗口来表示的，而不是切换当前界面。

某些特别复杂的应用可能会以树形配置拥有多个 [Router] 组件，由第一个负责完整的路由解析，并将结果提供给子树中的路由器使用。子树中的这些路由器不参与路由信息的解析，只是从第一个路由器那里获取结果来构建各自的子路由。

大多数应用只需要一个 [Router]。

## URL updates for web applications（Web 应用的 URL 更新）

在 Web 平台上，让浏览器地址栏中的 URL 与应用状态保持同步，能确保浏览器正确构建历史记录条目，使前进和后退按钮的行为符合用户预期。

如果应用状态的变化导致 [Router] 重建，[Router] 会通过 [routerDelegate] 的 [RouterDelegate.currentConfiguration] 方法和 [routeInformationParser] 的 [RouteInformationParser.restoreRouteInformation] 方法获取新的路由信息。

如果新路由信息中的位置（location）与当前位置不同，这会被视为一次导航事件，[PlatformRouteInformationProvider.routerReportsNewRouteInformation] 方法会以 `replace = false` 调用 [SystemNavigator.routeInformationUpdated]，通知引擎（进而通知浏览器）以新 URL 创建一条历史记录条目。否则，[PlatformRouteInformationProvider.routerReportsNewRouteInformation] 会以 `replace = true` 调用 [SystemNavigator.routeInformationUpdated]，用最新的 [RouteInformation] 更新当前的历史记录条目。

即使 [RouteInformation.uri] 没有变化，也可以通过调用 [Router.navigate] 方法（传入一个执行状态变更的回调），强制 [Router] 把新路由信息作为一次导航事件报告给 [routeInformationProvider]（进而报告给浏览器）。这会使 [Router] 以 [RouteInformationReportingType.navigate] 调用 [RouteInformationProvider.routerReportsNewRouteInformation]，从而使 [PlatformRouteInformationProvider] 无条件地推送一条新的历史记录条目。这样就能在不改变 URL 的情况下支持浏览器的前进和后退按钮。例如，滚动视图的滚动位置可以保存在 [RouteInformation.state] 中。使用 [Router.navigate] 更新滚动位置，会使浏览器创建一条新的历史记录条目，其中的 [RouteInformation.state] 存储着这个新的滚动位置。当用户点击返回按钮时，应用会回到之前的滚动位置，而地址栏中的 URL 不会改变。

也可以通过把状态变更放在传给 [Router.neglect] 的回调中执行，强制 [Router] 忽略某次导航事件。[Router] 会以 [RouteInformationReportingType.neglect] 调用 [RouteInformationProvider.routerReportsNewRouteInformation]，从而使 [PlatformRouteInformationProvider] 无条件地替换当前历史记录条目，即便它检测到了位置变化。

要完全放弃 URL 更新功能，可以为 [routeInformationProvider] 和 [routeInformationParser] 传入 null。通常不建议这样做，但在以下情况下可能是合适的：

- 应用不面向 Web 平台。

- 应用中存在多个路由器组件。只应有一个 [Router] 组件更新 URL（通常是由 [WidgetsApp.router]、[MaterialApp.router] 或 [CupertinoApp.router] 创建的最顶层那个）。

- 应用不需要利用浏览器的前进和后退按钮来实现应用内导航。

在其他情况下，强烈建议实现 [RouterDelegate.currentConfiguration] 和 [RouteInformationParser.restoreRouteInformation] 这两个 API，以便在 Web 平台上运行时提供最佳的用户体验。

## State Restoration（状态恢复）

如果 [Router] 配置了 [restorationScopeId]，且该子树已启用状态恢复功能，那么 [Router] 将在状态恢复期间恢复 [routerDelegate] 的当前配置。为此，在应用被操作系统终止之前，[RouterDelegate.currentConfiguration] 的值会被序列化并持久化保存。应用重启后，该值会被反序列化，并通过调用 [RouterDelegate.setRestoredRoutePath]（默认情况下只是调用 [RouterDelegate.setNewRoutePath]）传回给 [RouterDelegate]。使用所提供的配置信息来恢复其内部状态，是 [RouterDelegate] 自身的职责。

为了序列化和再次反序列化 [RouterDelegate.currentConfiguration]，[Router] 分别调用 [RouteInformationParser.restoreRouteInformation] 和 [RouteInformationParser.parseRouteInformation]。因此，如果提供了 [restorationScopeId]，也必须同时配置 [routeInformationParser]。

## 构造函数

### new

```dart
const Router({
  Key? key,
  RouteInformationProvider? routeInformationProvider,
  RouteInformationParser<T>? routeInformationParser,
  required RouterDelegate<T> routerDelegate,
  BackButtonDispatcher? backButtonDispatcher,
  String? restorationScopeId,
})
```

创建一个路由器。

如果此路由器不依赖路由信息，[routeInformationProvider] 和 [routeInformationParser] 可以为 null。一个常见的例子是完全根据应用状态构建内容的子路由器。

[routeInformationProvider] 和 [routeInformationParser] 必须同时提供，或同时不提供。

### withConfig

```dart
Router.withConfig({
  Key? key,
  required RouterConfig<T> config,
  String? restorationScopeId,
})
```

使用 [RouterConfig] 创建一个路由器。

如果此路由器不依赖路由信息，[RouterConfig.routeInformationProvider] 和 [RouterConfig.routeInformationParser] 可以为 null。一个常见的例子是完全根据应用状态构建内容的子路由器。

如果 [RouterConfig.routeInformationProvider] 不为 null，那么 [RouterConfig.routeInformationParser] 也必须不为 null。

## 静态方法

### maybeOf

```dart
Router<T>? maybeOf(BuildContext context)
```

从给定的 context 中获取最近的 [Router] 祖先。

此方法用于访问 [Router] 中的各个代理。例如，在为嵌套的 [Router] 创建 [ChildBackButtonDispatcher] 时，可以用它来访问父路由器的 [backButtonDispatcher]。

如果给定的 context 不存在 `Router` 祖先，此方法将返回 null。

另请参阅：

- [of]：一个类似的方法，返回不可为空的值，如果不存在 [Router] 祖先则会抛出异常。

### navigate

```dart
void navigate(BuildContext context, VoidCallback callback)
```

强制 [Router] 运行 [callback]，并在浏览器中创建一条新的历史记录条目。

Web 应用依赖 [Router] 报告新的路由信息，从而创建浏览器历史记录条目。[Router] 只有在检测到 [RouteInformation.uri] 发生变化时才会报告。如果希望即便位置没有变化，[Router] 也报告路由信息，可以使用此方法。在希望不改变 URL 就支持浏览器前进和后退按钮的场景中，这会很有用。

例如，你可以把滚动位置之类的某些状态存储到 [RouteInformation.state] 中。如果用此方法在同一个 URL 下多次更新滚动位置，浏览器会创建一叠新的历史记录条目，这些条目的 URL 相同，但 [RouteInformation.state] 不同，各自存储着新的滚动位置。如果用户点击浏览器中的后退按钮，浏览器会恢复历史记录条目中保存的滚动位置，而不改变 URL。

另请参阅：

- [Router]：更多关于路由信息报告的内容，请参阅 "URL updates for web applications" 一节。
- [neglect]：强制 [Router] 即便位置确实发生了变化，也不创建新的历史记录条目。

### neglect

```dart
void neglect(BuildContext context, VoidCallback callback)
```

强制 [Router] 运行 [callback]，且不在浏览器中创建新的历史记录条目。

Web 应用依赖 [Router] 报告新的路由信息，从而创建浏览器历史记录条目。[Router] 一旦检测到 [RouteInformation.uri] 发生变化，就会自动报告。

创建新的路由历史记录条目会让用户感觉自己访问了一个新页面，浏览器的返回按钮会将其带回上一条历史记录。如果不希望 [Router] 因运行 [callback] 而检测到变化时创建新的路由信息，可以使用此方法。

使用此方法仍会更新当前历史记录条目中的 URL 和状态。

另请参阅：

- [Router]：更多关于路由信息报告的内容，请参阅 "URL updates for web applications" 一节。
- [navigate]：强制 [Router] 即便位置没有变化，也创建新的历史记录条目。

### of

```dart
Router<T> of(BuildContext context)
```

从给定的 context 中获取最近的 [Router] 祖先。

此方法用于访问 [Router] 中的各个代理。例如，在为嵌套的 [Router] 创建 [ChildBackButtonDispatcher] 时，可以用它来访问父路由器的 [backButtonDispatcher]。

如果给定的 context 不存在 [Router] 祖先，此方法在 debug 模式下会触发断言，在 release 模式下会抛出异常。

另请参阅：

- [maybeOf]：一个类似的函数，但如果不存在 [Router] 祖先，它会返回 null 而不是抛出异常。

## 实例属性

### backButtonDispatcher

该路由器的返回按钮分发器。

两个常见的选择是：根路由器使用 [RootBackButtonDispatcher]，其他路由器使用 [ChildBackButtonDispatcher]。

### restorationScopeId

用于保存和恢复 [Router] 状态的恢复 ID。

如果此值非空，[Router] 会持久化保存 [RouterDelegate] 的当前配置（即 [RouterDelegate.currentConfiguration]）。在状态恢复期间，[Router] 会通过调用 [RouterDelegate.setRestoredRoutePath]（默认情况下只是调用 [RouterDelegate.setNewRoutePath]）把先前的配置告知 [RouterDelegate]。根据所提供的配置恢复其内部状态，是 [RouterDelegate] 的职责。

路由器使用 [RouteInformationParser] 来序列化和反序列化 [RouterDelegate.currentConfiguration]。因此，当 [restorationScopeId] 非空时，必须同时提供 [routeInformationParser]。

另请参阅：

- [RestorationManager]：解释了 Flutter 中状态恢复的工作原理。

### routeInformationParser

该路由器的路由信息解析器。

当 [Router] 从 [routeInformationProvider] 获取到新的路由信息时，[Router] 会使用此代理解析该路由信息并生成一个配置。该配置将被 [routerDelegate] 使用，并最终触发 [Router] 组件的重建。

由于此代理是 [routeInformationProvider] 的主要消费者，如果 [routeInformationProvider] 不为 null，此代理也必须不为 null。

### routeInformationProvider

该路由器的路由信息提供者。

首次构建时的值将被用作初始路由。[Router] 会监听此提供者，并在其发出通知时用新的名称重建。

如果此路由器不依赖路由信息来构建其内容，此值可以为 null。在这种情况下，[routeInformationParser] 也必须为 null。

### routerDelegate

该路由器的路由委托。

此代理消费来自 [routeInformationParser] 的配置，并为 [Router] 构建一个导航组件。

它也是 [backButtonDispatcher] 的主要响应者。[Router] 依赖 [RouterDelegate.popRoute] 来处理返回按钮。

如果 [RouterDelegate.currentConfiguration] 返回一个非空对象，此 [Router] 将选择启用 URL 更新功能。
