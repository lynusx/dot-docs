---
title: GestureRecognizerFactoryWithHandlers
slug: GestureRecognizerFactoryWithHandlers-class
---

用于创建手势识别器的工厂，具体逻辑委托给回调完成。

由 [RawGestureDetector.gestures] 使用。

## 构造函数

### new

```dart
const GestureRecognizerFactoryWithHandlers(
  GestureRecognizerFactoryConstructor<T> _constructor,
  GestureRecognizerFactoryInitializer<T> _initializer,
)
```

使用给定的回调创建一个手势识别器工厂。
