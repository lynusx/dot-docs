---
title: PlatformViewLink
slug: PlatformViewLink-class
---

将一个平台视图与 Flutter 框架连接起来。

为把平台视图（例如 Android 上的 android.view.View）与 Flutter 框架相嵌入，提供了通用的功能支持。

{@macro flutter.widgets.AndroidView.lifetime}

要实现一个新的平台视图组件，可在 `build` 方法中返回此组件。例如：

```dart
class FooPlatformView extends StatelessWidget {
  const FooPlatformView({super.key});
  @override
  Widget build(BuildContext context) {
    return PlatformViewLink(
      viewType: 'webview',
      onCreatePlatformView: createFooWebView,
      surfaceFactory: (BuildContext context, PlatformViewController controller) {
        return PlatformViewSurface(
          gestureRecognizers: gestureRecognizers,
          controller: controller,
          hitTestBehavior: PlatformViewHitTestBehavior.opaque,
        );
      },
   );
  }
}
```

`surfaceFactory` 和 `onCreatePlatformView` 只会在此组件的状态初始化时，或 `viewType` 发生变化时被调用。

## 构造函数

### new

```dart
const PlatformViewLink({
  Key? key,
  required PlatformViewSurfaceFactory surfaceFactory,
  required CreatePlatformViewCallback onCreatePlatformView,
  required String viewType,
})
```

构造一个 [PlatformViewLink] 组件。

另请参阅：

- [PlatformViewSurface]：关于 `surfaceFactory` 所返回组件的详细信息。
- [PlatformViewCreationParams]：说明实现 `createPlatformView` 时如何使用各个参数。

## 实例属性

### viewType

要嵌入的视图类型的唯一标识符。

通常此 viewType 已经在平台侧注册过。
