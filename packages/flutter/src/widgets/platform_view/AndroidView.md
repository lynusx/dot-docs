---
title: AndroidView
slug: AndroidView-class
---

在组件层级中嵌入一个 Android view。

要求 Android API level 23 或更高。

嵌入 Android view 是一项开销较大的操作，如果有 Flutter 等效方案，应尽量避免使用。

嵌入的 Android view 会像其他任何 Flutter 组件一样被绘制，变换（transformation）同样适用于它。

{@template flutter.widgets.AndroidView.layout}
此组件会填充所有可用空间，该对象的父级必须提供有界的布局约束。
{@endtemplate}

{@template flutter.widgets.AndroidView.gestures}
此组件参与 Flutter 的手势竞技场（gesture arena），并且仅当它赢得竞技场时，才会把触摸事件分发给平台视图。可以在 `gestureRecognizers` 构造函数参数中指定应分发给平台视图的具体手势。如果手势识别器集合为空，只有在没有其他手势识别器认领某个手势的情况下，该手势才会被分发给平台视图。
{@endtemplate}

Android view 对象是使用 [PlatformViewFactory](/javadoc/io/flutter/plugin/platform/PlatformViewFactory.html) 创建的。插件可以通过 [PlatformViewRegistry#registerViewFactory](/javadoc/io/flutter/plugin/platform/PlatformViewRegistry.html#registerViewFactory-java.lang.String-io.flutter.plugin.platform.PlatformViewFactory-) 注册平台视图工厂。

注册通常在插件的 registerWith 方法中完成，例如：

```java
  public static void registerWith(Registrar registrar) {
    registrar.platformViewRegistry().registerViewFactory("webview", WebViewFactory(registrar.messenger()));
  }
```

{@template flutter.widgets.AndroidView.lifetime}
平台视图的生命周期与此组件的 [State] 对象的生命周期相同。当 [State] 被销毁时，平台视图（以及相关辅助资源）会被惰性释放（部分资源会立即释放，部分则由平台的垃圾回收器释放）。当组件从组件树中移除、或在组件树内被移动时，有状态组件的 State 会被销毁。如果该有状态组件带有 key，且只是相对于其兄弟节点移动了位置，或者它带有 [GlobalKey] 并在组件树内被移动，则不会被销毁。
{@endtemplate}

## 构造函数

### new

```dart
const AndroidView({
  Key? key,
  required String viewType,
  PlatformViewCreatedCallback? onPlatformViewCreated,
  PlatformViewHitTestBehavior hitTestBehavior =
      PlatformViewHitTestBehavior.opaque,
  TextDirection? layoutDirection,
  Set<Factory<OneSequenceGestureRecognizer>>? gestureRecognizers,
  dynamic creationParams,
  MessageCodec<dynamic>? creationParamsCodec,
  Clip clipBehavior = Clip.hardEdge,
})
```

创建一个嵌入 Android view 的组件。

{@template flutter.widgets.AndroidView.constructorArgs}
如果 `creationParams` 不为 null，那么 `creationParamsCodec` 也必须不为 null。
{@endtemplate}

## 实例属性

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

默认为 [Clip.hardEdge]。

### creationParams

作为 args 参数传递给 [PlatformViewFactory#create](/javadoc/io/flutter/plugin/platform/PlatformViewFactory.html#create-android.content.Context-int-java.lang.Object-)。

插件可以用它向嵌入的 Android view 传递构造函数参数。

### creationParamsCodec

在把 `creationParams` 发送到平台侧之前，用于对其进行编码的编解码器。它应与传给 [PlatformViewFactory](/javadoc/io/flutter/plugin/platform/PlatformViewFactory.html#PlatformViewFactory-io.flutter.plugin.common.MessageCodec-) 构造函数的编解码器保持一致。

它通常是以下之一：[StandardMessageCodec]、[JSONMessageCodec]、[StringCodec] 或 [BinaryCodec]。

如果 [creationParams] 不为 null，此项也必须不为 null。

### gestureRecognizers

应转发给 Android view 的手势。

{@template flutter.widgets.AndroidView.gestureRecognizers.descHead}
此集合中各工厂构建出的手势识别器，会针对每个按在组件上的指针参与手势竞技场（gesture arena）。如果其中任意一个识别器赢得了竞技场，从按下事件开始的整个指针事件序列都会被分发给平台视图。

当此值为 null 时，会使用一个空的手势识别器工厂集合，此时只有在竞技场中没有其他成员认领某个指针事件序列的情况下，它才会被分发给平台视图。
{@endtemplate}

例如，在以下设置中，垂直方向的拖动手势不会被分发给 Android view，因为该垂直拖动手势已被父级 [GestureDetector] 认领。

```dart
GestureDetector(
  onVerticalDragStart: (DragStartDetails d) {},
  child: const AndroidView(
    viewType: 'webview',
  ),
)
```

要让 [AndroidView] 能够认领垂直拖动手势，可以在 [gestureRecognizers] 中传入一个垂直拖动手势识别器工厂，例如：

```dart
GestureDetector(
  onVerticalDragStart: (DragStartDetails details) {},
  child: SizedBox(
    width: 200.0,
    height: 100.0,
    child: AndroidView(
      viewType: 'webview',
      gestureRecognizers: <Factory<OneSequenceGestureRecognizer>>{
        Factory<OneSequenceGestureRecognizer>(
          () => EagerGestureRecognizer(),
        ),
      },
    ),
  ),
)
```

{@template flutter.widgets.AndroidView.gestureRecognizers.descFoot}
通过在 [gestureRecognizers] 中传入 [EagerGestureRecognizer] 的工厂，可以把平台视图配置为消耗所有落在其边界内的指针事件。[EagerGestureRecognizer] 是一种特殊的手势识别器，会在指针按下事件发生后立即认领该手势。

[gestureRecognizers] 属性中不能包含多个具有相同 [Factory.type] 的工厂。

更改 [gestureRecognizers] 会导致任何活跃的手势竞技场被拒绝（如果该平台视图正在积极参与某个竞技场的话）。
{@endtemplate}

### hitTestBehavior

{@template flutter.widgets.AndroidView.hitTestBehavior}
此组件在命中测试（hit testing）期间应表现出的行为。

默认为 [PlatformViewHitTestBehavior.opaque]。
{@endtemplate}

### layoutDirection

{@template flutter.widgets.AndroidView.layoutDirection}
用于嵌入视图的文字方向。

如果此值为 null，则改用环境中的 [Directionality]。
{@endtemplate}

### onPlatformViewCreated

{@template flutter.widgets.AndroidView.onPlatformViewCreated}
平台视图创建完成后要调用的回调。

可以为 null。
{@endtemplate}

### viewType

此组件要嵌入的 Android view 类型的唯一标识符。

必须已经为此类型注册过一个 [PlatformViewFactory](/javadoc/io/flutter/plugin/platform/PlatformViewFactory.html)。

另请参阅：

- [AndroidView]：其中给出了注册平台视图工厂的示例。
