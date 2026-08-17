---
title: PlatformViewsService
slug: PlatformViewsService-class
---

提供对平台视图服务的访问。

此服务允许创建和控制特定平台的视图。

## 静态方法

### initAndroidView

```dart
AndroidViewController initAndroidView({
  required int id,
  required String viewType,
  required TextDirection layoutDirection,
  dynamic creationParams,
  MessageCodec<dynamic>? creationParamsCodec,
  VoidCallback? onFocus,
})
```

{@template flutter.services.PlatformViewsService.initAndroidView}
为一个新的 Android 视图创建控制器。

`id` 参数是一个尚未使用的唯一标识符，用 [platformViewsRegistry] 生成。

`viewType` 参数是要创建的 Android 视图类型的标识符，该视图类型的工厂必须已经在平台侧注册。平台视图工厂通常由插件代码负责注册。插件可以通过 [PlatformViewRegistry#registerViewFactory](/javadoc/io/flutter/plugin/platform/PlatformViewRegistry.html#registerViewFactory-java.lang.String-io.flutter.plugin.platform.PlatformViewFactory-) 注册平台视图工厂。

`creationParams` 参数会作为 [PlatformViewFactory#create](/javadoc/io/flutter/plugin/platform/PlatformViewFactory.html#create-android.content.Context-int-java.lang.Object-) 的 args 参数传入。

`creationParamsCodec` 参数是用于在把 `creationParams` 发送到平台侧之前对其编码的编解码器。它应当与传给 [PlatformViewFactory](/javadoc/io/flutter/plugin/platform/PlatformViewFactory.html#PlatformViewFactory-io.flutter.plugin.common.MessageCodec-) 构造函数的编解码器一致，通常是以下几种之一：[StandardMessageCodec]、[JSONMessageCodec]、[StringCodec] 或 [BinaryCodec]。

`onFocus` 参数是一个回调，当 Android 视图请求获取输入焦点时会被调用。

只有在第一次调用 [AndroidViewController.setSize] 之后，才会创建该 Android 视图。

如果 `creationParams` 非空，那么 `creationParamsCodec` 也必须非空。
{@endtemplate}

此方法会尽可能使用 TLHC 实现。如果不支持该实现，则回退到使用 Virtual Display。

### initAppKitView

```dart
Future<AppKitViewController> initAppKitView({
  required int id,
  required String viewType,
  required TextDirection layoutDirection,
  dynamic creationParams,
  MessageCodec<dynamic>? creationParamsCodec,
  VoidCallback? onFocus,
})
```

用于创建 `AppKitView` 的工厂方法。

`id` 参数是一个尚未使用的唯一标识符，用 [platformViewsRegistry] 生成。

`viewType` 参数是要创建的 iOS 视图类型的标识符，该视图类型的工厂必须已经在平台侧注册。平台视图工厂通常由插件代码负责注册。

`onFocus` 参数是一个回调，当 UIKit 视图请求获取输入焦点时会被调用。如果 `creationParams` 非空，那么 `creationParamsCodec` 也必须非空。

### initExpensiveAndroidView

```dart
ExpensiveAndroidViewController initExpensiveAndroidView({
  required int id,
  required String viewType,
  required TextDirection layoutDirection,
  dynamic creationParams,
  MessageCodec<dynamic>? creationParamsCodec,
  VoidCallback? onFocus,
})
```

{@macro flutter.services.PlatformViewsService.initAndroidView}

使用此工厂时，Android 视图与 Flutter 组件会在 Android 视图层级上进行合成。

在运行 Android 9（API 28）及更早版本的设备上，或在性能较弱的设备上，使用此方法会带来性能损耗。在大多数情况下，应改用 [initAndroidView] 或 [initSurfaceAndroidView]。此方法总是创建一个“Hybrid Composition（HC）”视图。

### initHybridAndroidView

```dart
HybridAndroidViewController initHybridAndroidView({
  required int id,
  required String viewType,
  required TextDirection layoutDirection,
  dynamic creationParams,
  MessageCodec<dynamic>? creationParamsCodec,
  VoidCallback? onFocus,
})
```

{@macro flutter.services.PlatformViewsService.initAndroidView}

使用此工厂时，Android 视图与 Flutter 组件会在 Android 视图层级上进行合成。

此功能仅在运行 Vulkan、API 34 或更高版本的 Android 设备上受支持。此方法总是创建一个“Hybrid Composition++（HCPP）”视图。

### initSurfaceAndroidView

```dart
SurfaceAndroidViewController initSurfaceAndroidView({
  required int id,
  required String viewType,
  required TextDirection layoutDirection,
  dynamic creationParams,
  MessageCodec<dynamic>? creationParamsCodec,
  VoidCallback? onFocus,
})
```

{@macro flutter.services.PlatformViewsService.initAndroidView}

此方法会尽可能使用“Texture Layer Hybrid Composition（TLHC）”平台视图实现。如果不支持该实现，则回退到使用“Hybrid Composition”，即 [initExpensiveAndroidView] 所使用的模式。

### initUiKitView

```dart
Future<UiKitViewController> initUiKitView({
  required int id,
  required String viewType,
  UiKitViewGestureBlockingPolicy gestureBlockingPolicy =
      .fallbackToPluginDefault,
  required TextDirection layoutDirection,
  dynamic creationParams,
  MessageCodec<dynamic>? creationParamsCodec,
  VoidCallback? onFocus,
})
```

用于创建 `UiKitView` 的工厂方法。

`id` 参数是一个尚未使用的唯一标识符，用 [platformViewsRegistry] 生成。

`viewType` 参数是要创建的 iOS 视图类型的标识符，该视图类型的工厂必须已经在平台侧注册。平台视图工厂通常由插件代码负责注册。

`onFocus` 参数是一个回调，当 UIKit 视图请求获取输入焦点时会被调用。如果 `creationParams` 非空，那么 `creationParamsCodec` 也必须非空。

参见：https://docs.flutter.dev/platform-integration/ios/platform-views

