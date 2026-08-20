---
title: ClosureMirror
slug: ClosureMirror-class
---

[ClosureMirror] 反映一个闭包。

[ClosureMirror] 提供了执行其所对应对象以及内省其函数的能力。

## 实例属性

### function

no setter
与此闭包关联的函数的镜像。

函数的隐式闭包所关联的函数就是该函数本身。

具有 [:call:] 方法的类的实例所关联的函数就是该 [:call:] 方法。

Dart 实现可以选择为每个闭包表达式创建一个类，在这种情况下 [:function:] 将与 [:type.declarations[#call]:] 相同。但 Dart 语言模型并不要求如此。更典型的实现是为每种类型签名使用单一的闭包类，其调用方法会分派到闭包中持有的函数，而不是由调用方法直接实现闭包体。因此不能依赖来自不同闭包表达式的闭包拥有不同的类（[:type:]），但可以依赖它们拥有不同的函数（[:function:]）。

## 实例方法

### apply

```dart
InstanceMirror apply(
  List<dynamic> positionalArguments, [
  Map<Symbol, dynamic> namedArguments = const <Symbol, dynamic>{},
])
```

执行该闭包并返回其结果的镜像。

设 _f_ 为此镜像所反映的闭包，设 _a1, ..., an_ 为 [positionalArguments] 的元素，设 _k1, ..., km_ 为 [namedArguments].keys 各元素所表示的标识符，设 _v1, ..., vm_ 为 [namedArguments].values 的元素。

那么此方法将执行方法调用 _f(a1, ..., an, k1: v1, ..., km: vm)_。

如果调用返回结果 _r_，此方法返回调用 [reflect]\(_r_\) 的结果。

如果调用导致编译错误，效果与遇到非反射式编译错误相同。

如果调用抛出了未被捕获的异常 _e_，此方法会抛出 _e_。
