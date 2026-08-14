---
title: Factory
slug: Factory-class
---

一个工厂接口，同时会上报所创建对象的类型。

## 构造函数

### new

```dart
const Factory(ValueGetter<T> constructor)
```

创建一个新的工厂。

## 实例属性

### constructor

创建一个类型为 T 的新对象。

### type

no setter
此工厂所创建对象的类型。
