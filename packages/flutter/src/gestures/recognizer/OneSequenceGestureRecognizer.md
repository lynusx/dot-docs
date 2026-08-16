---
title: OneSequenceGestureRecognizer
slug: OneSequenceGestureRecognizer-class
---

一次只能识别一个手势的手势识别器的基类。例如，单个 [TapGestureRecognizer] 永远不会同时识别出两次点击，即使有多个指针同时放在同一个组件上。

这与例如 [MultiTapGestureRecognizer] 形成对比，后者独立管理每个指针，可以将多个同时发生的触摸各自识别为一次单独的点击。

## 构造函数

### new

```dart
OneSequenceGestureRecognizer({
  Object? debugOwner,
  Set<PointerDeviceKind>? supportedDevices,
  AllowedButtonsFilter allowedButtonsFilter,
})
```

初始化该对象。

{@macro flutter.gestures.GestureRecognizer.supportedDevices}

## 实例属性

### team

无 setter
此识别器所属的组（team），如果有的话。

如果 [team] 为 null，此识别器会直接在 [GestureArenaManager] 中竞争，以将一系列指针事件识别为一个手势。如果 [team] 非 null，此识别器会与同组的其他识别器一起，作为一个整体在竞技场中竞争。

只有在识别器尚未参与竞技场时，才能将其分配给某个组。例如，通常会在刚创建识别器之后就将其分配给某个组。

### team

[team] 只能被设置一次。

## 实例方法

### didStopTrackingLastPointer

```dart
void didStopTrackingLastPointer(int pointer)
```

当此识别器正在跟踪的指针数量从一个变为零时调用。

给定的指针 ID 是此识别器最后跟踪的那个指针的 ID。

### handleEvent

```dart
void handleEvent(PointerEvent event)
```

当一个指针事件被路由给此识别器时调用。

只要该指针仍在被跟踪，此方法就会针对每个指针事件被调用。通常，此识别器会在 [addAllowedPointer] 中开始跟踪该指针，这意味着 [handleEvent] 会从传递给 [addAllowedPointer] 的那个 [PointerDownEvent] 开始被调用。

另请参阅：

- [startTrackingPointer]，用于使指针事件被路由给此识别器。
- [stopTrackingPointer]，用于停止将事件路由给此识别器。
- [stopTrackingIfPointerNoLongerDown]，根据条件停止将事件路由给此识别器。

### resolve

```dart
void resolve(GestureDisposition disposition)
```

以给定的裁决结果，裁决此识别器在每个手势竞技场中的参与状态。

### resolvePointer

```dart
void resolvePointer(int pointer, GestureDisposition disposition)
```

以给定的裁决结果，裁决此识别器在给定手势竞技场中的参与状态。

### startTrackingPointer

```dart
void startTrackingPointer(int pointer, [Matrix4? transform])
```

使与给定指针 ID 相关的事件被路由给此识别器。

指针事件会先按照 `transform` 进行变换，再传递给 [handleEvent]。`transform` 参数的值通常来自 [PointerDownEvent.transform]，用于将事件从全局坐标空间变换到事件接收方的坐标空间。如果不需要变换，此参数可以为 null。

使用 [stopTrackingPointer] 可以移除此函数添加的路由。

此方法还会将此识别器（如果 [team] 非 null，则为其所属的组）添加到指定指针对应的手势竞技场中。

此方法由 [OneSequenceGestureRecognizer.addAllowedPointer] 调用。

### stopTrackingIfPointerNoLongerDown

```dart
void stopTrackingIfPointerNoLongerDown(PointerEvent event)
```

如果给定事件是 [PointerUpEvent] 或 [PointerCancelEvent] 事件，则停止跟踪与该事件关联的指针。

### stopTrackingPointer

```dart
void stopTrackingPointer(int pointer)
```

停止将与给定指针 ID 相关的事件路由给此识别器。

如果此函数将被跟踪的指针数量减少到零，它会同步调用 [didStopTrackingLastPointer]。

使用 [startTrackingPointer] 可以最初添加这些路由。
