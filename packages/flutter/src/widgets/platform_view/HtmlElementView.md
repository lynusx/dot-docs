---
title: HtmlElementView
slug: HtmlElementView-class
---

在 Flutter web 的组件层级中嵌入一个 HTML 元素。

嵌入的 HTML 与其他任何 Flutter 组件一样参与布局，变换（例如不透明度、裁剪）同样适用于它。

{@macro flutter.widgets.AndroidView.layout}

嵌入 HTML 是一项*可能开销较大*的操作，如果有 Flutter 等效方案，应尽量避免使用（详见下方 **`isVisible` 参数** 一节）。此组件适用于将原生 HTML 元素集成到 Flutter web 应用中，例如一个 `<video>` 标签，或用来渲染 [Google Map](https://pub.dev/packages/google_maps_flutter) 的 `<div>`。

此组件**仅适用于 Flutter web**。要在其他平台上嵌入 web 内容，请考虑使用 [`webview_flutter` 插件](https://pub.dev/packages/webview_flutter)。

## Usage（用法）

使用 `HtmlElementView` 组件有两种方式：

### `HtmlElementView.fromTagName`

[HtmlElementView.fromTagName] 构造函数会创建由 `tagName` 指定的 HTML 元素，并将其传给 `onElementCreated` 回调，在其中可以对其进行自定义：

```dart
// In a `build` method...
HtmlElementView.fromTagName(
  tagName: 'div',
  onElementCreated: myOnElementCreated,
);
```

此示例创建了一个 `<div>` 元素，然后用创建好的 `<div>` 调用 `onElementCreated` 回调，因此可以在它被附加到 DOM **之前**对其进行自定义。

（关于 `onElementCreated` 的更多细节，请参阅下面的 **Lifecycle** 一节。）

### Using the `PlatformViewRegistry`（使用 `PlatformViewRegistry`）

用于实现 [HtmlElementView.fromTagName] 的这些基础组件，也可以通过 `dart:ui_web` 的 `platformViewRegistry` 供一般用途使用。

通过这些基础组件创建一个 `HtmlElementView` 需要两个步骤：

#### 1. `registerViewFactory`

首先，需要为给定的 `viewType` 注册一个 `viewFactory` 函数。Flutter web 会调用这个工厂函数来创建随后要被附加的 `element`：

```dart
import 'dart:ui_web' as ui_web;
import 'package:web/web.dart' as web;

void registerRedDivFactory() {
  ui_web.platformViewRegistry.registerViewFactory(
    'my-view-type',
    (int viewId, {Object? params}) {
      // Create and return an HTML Element from here
      final web.HTMLDivElement myDiv = web.HTMLDivElement()
        ..id = 'some_id_$viewId'
        ..style.backgroundColor = 'red'
        ..style.width = '100%'
        ..style.height = '100%';
      return myDiv;
    },
  );
}
```

`registerViewFactory` **必须**在 `build` 方法之外调用，这样注册好的函数才能在 `build` 发生时可用。

以下是可以用作 `viewFactory` 的不同函数类型：

- [`typedef ui_web.PlatformViewFactory`](https://api.flutter.dev/flutter/dart-ui_web/PlatformViewFactory.html)
- [`typedef ui_web.ParameterizedPlatformViewFactory`](https://api.flutter.dev/flutter/dart-ui_web/ParameterizedPlatformViewFactory.html)

#### 2. `HtmlElementView` widget

一旦工厂注册完成，就可以把一个 `viewType` 的 `HtmlElementView` 组件添加到组件树中，就像这样：

```dart
// In a `build` method...
const HtmlElementView(
  viewType: 'my-view-type',
  onPlatformViewCreated: myOnPlatformViewCreated,
  creationParams: <String, Object?>{
    'key': 'someValue',
  },
);
```

[viewType] **必须**与之前用于 `registerViewFactory` 的值一致。

[creationParams]（可选）会被传给你的 `viewFactory` 函数，如果该函数接受它们的话。

[onPlatformViewCreated] 会在 `viewFactory` 创建的平台视图（`element`）被附加到 DOM 之前，以其 `viewId` 作为参数被调用。

可以用 `ui_web.platformViewRegistry.`[`getViewById` 方法](https://api.flutter.dev/flutter/dart-ui_web/PlatformViewRegistry/getViewById.html)，通过 `viewId` 获取所创建的 `element`（与在 [HtmlElementView.fromTagName] 中传给 `onElementCreated` 的是同一个）。

（关于 `onPlatformViewCreated` 的更多细节，请参阅下面的 **Lifecycle** 一节。）

## Lifecycle（生命周期）

`HtmlElementView` 组件的行为与其他任何 Flutter 无状态组件一样，但多了一个额外的生命周期方法：`onPlatformViewCreated` / `onElementCreated`（取决于所用的构造函数，见上文 **Usage**）。

这两个回调的区别在于它们接收的参数：

- `onPlatformViewCreated` 会以创建出的 `viewId` 作为参数被调用，需要用 `ui_web.platformViewRegistry.getViewById` 来获取创建的元素（参见 [PlatformViewCreatedCallback]）。
- `onElementCreated` 会直接以创建出的 `element` 作为参数被调用，跳过其 `viewId`（参见 [ElementCreatedCallback]）。

这两个回调都会在 HTML `element` 被创建**之后**、但被附加到 DOM **之前**调用。

### HTML Lifecycle（HTML 生命周期）

浏览器 DOM API 为 `HtmlElementView` 的根 `element` 提供了额外的 HTML 生命周期回调。

#### Element Attached To The DOM（元素附加到 DOM）

JS 代码通常习惯用选择器来定位所需的 DOM 元素，而不是直接接受这些 DOM 元素。在这些情况下，`element` **必须**已经附加到 DOM 上，选择器才能正常工作。

下面的示例演示了**如何创建一个 `onElementAttached` 函数**，该函数会在根 `element` 被附加到 DOM 时被调用，实现方式是在 `onElementCreated` 生命周期方法中，通过 `package:web` 使用 `ResizeObserver`：

```dart
import 'dart:js_interop';
import 'package:web/web.dart' as web;

// Called after `element` is attached to the DOM.
void onElementAttached(web.HTMLDivElement element) {
  final web.Element? located = web.document.querySelector('#someIdThatICanFindLater');
  assert(located == element, 'Wrong `element` located!');
  // Do things with `element` or `located`, or call your code now...
  element.style.backgroundColor = 'green';
}

void onElementCreated(Object element) {
  element as web.HTMLDivElement;
  element.style.backgroundColor = 'red';
  element.id = 'someIdThatICanFindLater';

  // Create the observer
  final web.ResizeObserver observer = web.ResizeObserver((
    JSArray<web.ResizeObserverEntry> entries,
    web.ResizeObserver observer,
  ) {
    if (element.isConnected) {
      // The observer is done, disconnect it.
      observer.disconnect();
      // Call our callback.
      onElementAttached(element);
    }
  }.toJS);

  // Connect the observer.
  observer.observe(element);
}
```

- 关于 [`ResizeObserver` 的更多内容，请参阅 MDN](https://developer.mozilla.org/en-US/docs/Web/API/Resize_Observer_API)。

#### Other Observers（其他观察者）

上面的示例使用 `ResizeObserver`，是因为它可以直接应用于即将被附加的 `element`。另一个可用于此目的的观察者（需要多写一点代码）是 [`MutationObserver`](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver)。

`MutationObserver` 需要 `HtmlElementView` 将要被插入其中的父元素。获取平台视图父元素的一种安全方式，是获取正在渲染该 `HtmlElementView` 的 [FlutterView] 的 `hostElement`。

可以通过以下方式获取当前 [FlutterView] 的 `hostElement`：

```dart
import 'dart:js_interop';
import 'dart:ui_web' as ui_web;
import 'package:flutter/widgets.dart';

void useHostElement(BuildContext context) {
  final int flutterViewId = View.of(context).viewId;
  final JSAny? hostElement = ui_web.views.getHostElement(flutterViewId);
  // Use `package:web` with `hostElement`...
}
```

**重要提示：** `FlutterView.viewId` 与传给 `viewFactory` 的 `viewId` 参数标识的是**不同的对象**：

- `flutterViewId`（来自 `View.of(context)`）表示 web 应用当前正在渲染所在的 [FlutterView]。
- `viewId`（传给 `viewFactory` 函数）表示正被附加到应用中的这个 `HtmlElementView` 实例的唯一 ID。

关于 [FlutterView] 的更多内容，请参阅 Flutter 的 API 文档：

- [`View.of`](https://api.flutter.dev/flutter/widgets/View/of.html)
- [`getHostElement`](https://main-api.flutter.dev/flutter/dart-ui_web/FlutterViewManagerProxy/getHostElement.html)

## Pointer events（指针事件）

为了让 `HtmlElementView` 的内容具备交互性，它们被允许处理 `pointer-events`。这可能导致 Flutter 错过某些事件，因为这些事件已被 `HtmlElementView` 处理，而没有被 Flutter 看到。

在某些需要将 Flutter 内容叠放在 `HtmlElementView` 之上的场景中，[`package:pointer_interceptor`](https://pub.dev/packages/pointer_interceptor) 可能会有所帮助。另外，也可以在 `onElementCreated` 中设置 `pointer-events: none` 属性；但这会阻止**所有**与底层 HTML 内容的交互。

如果 `HtmlElementView` 是一个 `<iframe>` 元素，Flutter 将不会收到落在该 `<iframe>` 内的指针事件（点击/轻触、拖动、放下等）。在这些情况下，`HtmlElementView` 看起来就像是*吞掉*了这些事件，而没有参与 Flutter 的手势检测。

## `isVisible` parameter（`isVisible` 参数）

在 `canvas` 像素之间渲染自定义 HTML 内容（来自 `HtmlElementView`）意味着 Flutter web 引擎需要把画布绘制*拆分*成绘制在 HTML 内容*之下*的元素，以及绘制在其*之上*的元素。

在 Flutter web 引擎中，每一处这样*为夹入 HTML 内容而对画布做的拆分*都被称为一个 **overlay（叠加层）**。

场景中出现的每个 _overlay_ 都会对内存和执行性能产生影响，因此最好将其数量降到最低；浏览器在给定时刻对单个场景所支持的 _overlay_ 数量是有限的。

`HtmlElementView` 对象有一个 `isVisible` 属性，可以通过 `registerViewFactory` 或 `fromTagName` 传入。`isVisible` 表示该 `HtmlElementView` 是否会在屏幕上绘制像素。

正确设置这个值有助于 Flutter web 渲染引擎优化渲染特定场景所需的 _overlay_ 数量。

一般情况下，`isVisible` 应保持其默认值 `true`；但在某些 `HtmlElementView`（例如 `pointer_interceptor` 或 `Link` 组件）中，可以将其设为 `false`，这样引擎就不会为了在不绘制任何像素的视图之上渲染 Flutter 内容而*浪费*一个 overlay。

## 构造函数

### new

```dart
const HtmlElementView({
  Key? key,
  required String viewType,
  PlatformViewCreatedCallback? onPlatformViewCreated,
  Object? creationParams,
  PlatformViewHitTestBehavior hitTestBehavior =
      PlatformViewHitTestBehavior.opaque,
})
```

为 Flutter web 创建一个平台视图。

`viewType` 用于标识要创建的平台视图的类型。

### fromTagName

```dart
HtmlElementView.fromTagName({
  Key? key,
  required String tagName,
  bool isVisible = true,
  ElementCreatedCallback? onElementCreated,
  PlatformViewHitTestBehavior hitTestBehavior =
      PlatformViewHitTestBehavior.opaque,
})
```

创建一个平台视图，用于创建由 [tagName] 指定的 DOM 元素。

[isVisible] 表示该视图对用户是否可见。将此值设为 false，可以让渲染管线在知道该视图不会在屏幕上绘制任何像素的前提下，执行额外的优化。

[onElementCreated] 会在 DOM 元素被创建时调用。应用可以用它通过添加属性和样式来自定义该元素。此方法会在元素被附加到 DOM *之前*调用。

## 实例属性

### creationParams

作为已注册视图工厂的第 2 个参数（即 `params`）传入。

### hitTestBehavior

{@macro flutter.widgets.AndroidView.hitTestBehavior}

### onPlatformViewCreated

平台视图创建完成后要调用的回调。

此方法会在平台视图被附加到 DOM *之前*调用。

可以为 null。

### viewType

此组件要嵌入的 HTML 视图类型的唯一标识符。

必须已经为此类型注册过一个 PlatformViewFactory。
