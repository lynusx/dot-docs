---
title: GestureRecognizerFactory
slug: GestureRecognizerFactory-class
---

Factory for creating gesture recognizers.

`T` is the type of gesture recognizer this class manages.

Used by [RawGestureDetector.gestures].

## 构造函数

### new

```dart
const GestureRecognizerFactory()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例方法

### constructor

```dart
T constructor()
```

Must return an instance of T.

### initializer

```dart
void initializer(T instance)
```

Must configure the given instance (which will have been created by `constructor`).

This normally means setting the callbacks.

