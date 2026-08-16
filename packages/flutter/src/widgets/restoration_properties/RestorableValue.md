---
title: RestorableValue
slug: RestorableValue-class
---

一个 [RestorableProperty]，它使被包装的值可以通过 [value] 获取器和设置器被所属的 [State] 对象访问。

每当设置了新的 [value]，都会调用 [didUpdateValue]。如果新值改变了 [toPrimitives] 的返回值，子类应在该方法中调用 [notifyListeners]。

## 使用 RestorableValue

{@tool dartpad}
一个拥有可恢复 [int] 属性的 [StatefulWidget]。

** See code in examples/api/lib/widgets/restoration_properties/restorable_value.0.dart **
{@end-tool}

## 创建子类

{@tool snippet}
以下示例展示了如何创建一个新的 [RestorableValue] 子类，此处以 [Duration] 类为例。

```dart
class RestorableDuration extends RestorableValue<Duration> {
  @override
  Duration createDefaultValue() => Duration.zero;

  @override
  void didUpdateValue(Duration? oldValue) {
    if (oldValue == null || oldValue.inMicroseconds != value.inMicroseconds) {
      notifyListeners();
    }
  }

  @override
  Duration fromPrimitives(Object? data) {
    if (data != null) {
      return Duration(microseconds: data as int);
    }
    return Duration.zero;
  }

  @override
  Object toPrimitives() {
    return value.inMicroseconds;
  }
}
```

{@end-tool}

另请参阅：

- [RestorableProperty]，此类的父类。
- [RestorationMixin]，[RestorableValue] 必须注册到其中才能正常工作。
- [RestorationManager]，其中概述了 Flutter 中状态恢复的工作原理。

## 实例属性

### value

无设置器（no setter）
存储在此属性中的当前值。

当前值的表示会被存储在恢复数据中。在状态恢复过程中，该属性会将值恢复为收集所依据的恢复数据时它所具有的值。

只有在该属性通过调用 [RestorationMixin.registerForRestoration] 向 [RestorationMixin] 注册之后，才能访问 [value]。

## 实例方法

### didUpdateValue

```dart
void didUpdateValue(T? oldValue)
```

每当给 [value] 赋新值时都会调用此方法。

新值可以通过常规的 [value] 获取器访问，而之前的值则作为 `oldValue` 提供。

如果新值改变了 [toPrimitives] 的返回值，子类应在该方法中调用 [notifyListeners]。
