---
title: PlatformViewLink
slug: PlatformViewLink-class
---

Links a platform view with the Flutter framework.

Provides common functionality for embedding a platform view (e.g an android.view.View on Android) with the Flutter framework.

{@macro flutter.widgets.AndroidView.lifetime}

To implement a new platform view widget, return this widget in the `build` method. For example:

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

The `surfaceFactory` and the `onCreatePlatformView` are only called when the state of this widget is initialized, or when the `viewType` changes.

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

Construct a [PlatformViewLink] widget.

See also:

- [PlatformViewSurface] for details on the widget returned by `surfaceFactory`.
- [PlatformViewCreationParams] for how each parameter can be used when implementing `createPlatformView`.

## 实例属性

### viewType
The unique identifier for the view type to be embedded.

Typically, this viewType has already been registered on the platform side.

