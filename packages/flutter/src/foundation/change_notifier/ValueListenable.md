---
title: ValueListenable
slug: ValueListenable-class
---

为暴露 [value] 的 [Listenable] 子类提供的接口。

此接口由 [ValueNotifier<T>] 和 [Animation<T>] 实现，使其他 API 可以互换地接受这两种实现中的任意一种。

另请参阅：

- [ValueListenableBuilder]，一个组件，每当 [ValueListenable] 对象触发通知时，就使用构建器回调进行重建，并向构建器提供该对象的值。

## 构造函数

### new

```dart
const ValueListenable()
```

此构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

## 实例属性

### value

无设置器
该对象的当前值。

当该值发生变化时，通过 [addListener] 注册的回调会被调用。
