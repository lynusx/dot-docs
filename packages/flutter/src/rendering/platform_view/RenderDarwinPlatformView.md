---
title: RenderDarwinPlatformView
slug: RenderDarwinPlatformView-class
---

iOS 和 macOS 平台视图的通用渲染层功能。

为 iOS 和 macOS 平台视图提供基本的渲染逻辑。子类应重写 handleEvent 以执行自定义事件逻辑。T 表示对应组件的视图控制器的类。

## 构造函数

### new

```dart
RenderDarwinPlatformView({
  required T viewController,
  required PlatformViewHitTestBehavior hitTestBehavior,
  required Set<Factory<OneSequenceGestureRecognizer>> gestureRecognizers,
})
```

为平台视图创建一个渲染对象。

## 实例属性

### hitTestBehavior

在命中测试（hit test）期间的行为方式。

### viewController

无设置器（setter）
由此控制器控制的平台视图的唯一标识符。

## 实例方法

### updateGestureRecognizers

```dart
void updateGestureRecognizers(
  Set<Factory<OneSequenceGestureRecognizer>> gestureRecognizers,
)
```

{@macro flutter.rendering.PlatformViewRenderBox.updateGestureRecognizers}
