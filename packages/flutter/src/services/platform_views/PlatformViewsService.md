---
title: PlatformViewsService
slug: PlatformViewsService-class
---

Provides access to the platform views service.

This service allows creating and controlling platform-specific views.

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
Creates a controller for a new Android view.

The `id` argument is an unused unique identifier generated with [platformViewsRegistry].

The `viewType` argument is the identifier of the Android view type to be created, a factory for this view type must have been registered on the platform side. Platform view factories are typically registered by plugin code. Plugins can register a platform view factory with [PlatformViewRegistry#registerViewFactory](/javadoc/io/flutter/plugin/platform/PlatformViewRegistry.html#registerViewFactory-java.lang.String-io.flutter.plugin.platform.PlatformViewFactory-).

The `creationParams` argument will be passed as the args argument of [PlatformViewFactory#create](/javadoc/io/flutter/plugin/platform/PlatformViewFactory.html#create-android.content.Context-int-java.lang.Object-)

The `creationParamsCodec` argument is the codec used to encode `creationParams` before sending it to the platform side. It should match the codec passed to the constructor of [PlatformViewFactory](/javadoc/io/flutter/plugin/platform/PlatformViewFactory.html#PlatformViewFactory-io.flutter.plugin.common.MessageCodec-). This is typically one of: [StandardMessageCodec], [JSONMessageCodec], [StringCodec], or [BinaryCodec].

The `onFocus` argument is a callback that will be invoked when the Android View asks to get the input focus.

The Android view will only be created after [AndroidViewController.setSize] is called for the first time.

If `creationParams` is non null then `creationParamsCodec` must not be null.
{@endtemplate}

This attempts to use the TLHC implementation when possible. In cases where that is not supported, it falls back to using Virtual Display.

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

Factory method to create an `AppKitView`.

The `id` parameter is an unused unique identifier generated with [platformViewsRegistry].

The `viewType` parameter is the identifier of the iOS view type to be created, a factory for this view type must have been registered on the platform side. Platform view factories are typically registered by plugin code.

The `onFocus` parameter is a callback that will be invoked when the UIKit view asks to get the input focus. If `creationParams` is non null then `creationParamsCodec` must not be null.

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

When this factory is used, the Android view and Flutter widgets are composed at the Android view hierarchy level.

Using this method has a performance cost on devices running Android 9 (api 28) or earlier, or on underpowered devices. In most situations, you should use [initAndroidView] or [initSurfaceAndroidView] instead. Always creates a "Hybrid Composition (HC)" view.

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

When this factory is used, the Android view and Flutter widgets are composed at the Android view hierarchy level.

This functionality is only supported on Android devices running Vulkan on API 34 or newer. Always creates a "Hybrid Composition++ (HCPP)" view.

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

This attempts to use the "Texture Layer Hybrid Composition (TLHC)" platform view implementation when possible. In cases where that is not supported, it falls back to using "Hybrid Composition", which is the mode used by [initExpensiveAndroidView].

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

Factory method to create a `UiKitView`.

The `id` parameter is an unused unique identifier generated with [platformViewsRegistry].

The `viewType` parameter is the identifier of the iOS view type to be created, a factory for this view type must have been registered on the platform side. Platform view factories are typically registered by plugin code.

The `onFocus` parameter is a callback that will be invoked when the UIKit view asks to get the input focus. If `creationParams` is non null then `creationParamsCodec` must not be null.

See: https://docs.flutter.dev/platform-integration/ios/platform-views

