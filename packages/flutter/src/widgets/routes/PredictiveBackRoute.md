---
title: PredictiveBackRoute
slug: PredictiveBackRoute-class
---

An interface for a route that supports predictive back gestures.

See also:

- [PredictiveBackPageTransitionsBuilder], which builds page transitions for predictive back.

## 实例属性

### isCurrent
no setter
Whether this route is the top-most route on the navigator.

### popGestureEnabled
no setter
Whether a pop gesture can be started by the user for this route.

## 实例方法

### handleCancelBackGesture

```dart
void handleCancelBackGesture()
```

Handles a predictive back gesture ending in cancellation.

### handleCommitBackGesture

```dart
void handleCommitBackGesture()
```

Handles a predictive back gesture ending successfully.

### handleStartBackGesture

```dart
void handleStartBackGesture({double progress = 0.0})
```

Handles a predictive back gesture starting.

The `progress` parameter indicates the progress of the gesture from 0.0 to 1.0, as in [PredictiveBackEvent.progress].

### handleUpdateBackGestureProgress

```dart
void handleUpdateBackGestureProgress({required double progress})
```

Handles a predictive back gesture updating as the user drags across the screen.

The `progress` parameter indicates the progress of the gesture from 0.0 to 1.0, as in [PredictiveBackEvent.progress].

