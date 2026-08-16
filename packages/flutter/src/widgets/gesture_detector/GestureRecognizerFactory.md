---
title: GestureRecognizerFactory
slug: GestureRecognizerFactory-class
---

用于创建手势识别器的工厂。

`T` 是该类所管理的手势识别器类型。

由 [RawGestureDetector.gestures] 使用。

## 构造函数

### new

```dart
const GestureRecognizerFactory()
```

抽象的 const 构造函数。该构造函数使子类得以提供 const 构造函数，从而可用于 const 表达式中。

## 实例方法

### constructor

```dart
T constructor()
```

必须返回一个 T 类型的实例。

### initializer

```dart
void initializer(T instance)
```

必须配置给定的实例（该实例是由 `constructor` 创建的）。

这通常意味着设置各种回调。
