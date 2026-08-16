---
title: PredictiveBackRoute
slug: PredictiveBackRoute-class
---

支持预测性返回手势的路由所使用的接口。

另请参阅：

- [PredictiveBackPageTransitionsBuilder],用于为预测性返回构建页面过渡效果。

## 实例属性

### isCurrent

无 setter
该路由是否是导航器中最顶层的路由。

### popGestureEnabled

无 setter
用户是否可以为该路由发起返回手势。

## 实例方法

### handleCancelBackGesture

```dart
void handleCancelBackGesture()
```

处理以取消结束的预测性返回手势。

### handleCommitBackGesture

```dart
void handleCommitBackGesture()
```

处理成功结束的预测性返回手势。

### handleStartBackGesture

```dart
void handleStartBackGesture({double progress = 0.0})
```

处理开始的预测性返回手势。

`progress` 参数表示手势的进度,取值范围从 0.0 到 1.0,与 [PredictiveBackEvent.progress] 中的含义一致。

### handleUpdateBackGestureProgress

```dart
void handleUpdateBackGestureProgress({required double progress})
```

处理用户在屏幕上拖动时不断更新的预测性返回手势。

`progress` 参数表示手势的进度,取值范围从 0.0 到 1.0,与 [PredictiveBackEvent.progress] 中的含义一致。
