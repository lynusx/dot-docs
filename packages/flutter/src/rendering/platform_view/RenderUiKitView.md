---
title: RenderUiKitView
slug: RenderUiKitView-class
---

用于 iOS UIKit UIView 的渲染对象。

[RenderUiKitView] 负责对 iOS [UIView](https://developer.apple.com/documentation/uikit/uiview) 进行尺寸调整和显示。

UIView 会作为 FlutterView 的子视图添加，并由 Quartz 进行合成。

viewController 通常由 [PlatformViewsRegistry.getNextPlatformViewId] 生成，UIView 必须通过调用 [PlatformViewsService.initUiKitView] 来创建。

{@macro flutter.rendering.RenderAndroidView.layout}

{@macro flutter.rendering.RenderAndroidView.gestures}

另请参阅：

- [UiKitView]，用于显示 UIView 的组件。
- [PlatformViewsService]，用于控制平台视图的服务。

## 构造函数

### new

```dart
RenderUiKitView({
  required T viewController,
  required PlatformViewHitTestBehavior hitTestBehavior,
  required Set<Factory<OneSequenceGestureRecognizer>> gestureRecognizers,
})
```

为 iOS UIView 创建一个渲染对象。

## 实例方法

### updateGestureRecognizers

```dart
void updateGestureRecognizers(
  Set<Factory<OneSequenceGestureRecognizer>> gestureRecognizers,
)
```

override
{@macro flutter.rendering.PlatformViewRenderBox.updateGestureRecognizers}
