---
title: ObjectMirror
slug: ObjectMirror-class
---

[ObjectMirror] 是 [InstanceMirror]、[ClassMirror] 和 [LibraryMirror] 的公共父接口，表示它们的共有功能。

就镜像库而言，这些类型都是"类对象式"的，因为它们都支持方法调用和字段访问。真正的 Dart 对象由 [InstanceMirror] 类型表示。

另请参阅 [InstanceMirror]、[ClassMirror] 和 [LibraryMirror]。

## 实例方法

### delegate

```dart
delegate(Invocation invocation)
```

对此 [ObjectMirror] 所对应的对象执行 [invocation]。

等价于：

if (invocation.isGetter) { return this.getField(invocation.memberName).reflectee; } else if (invocation.isSetter) { return this.setField(invocation.memberName, invocation.positionalArguments[0]).reflectee; } else { return this.invoke(invocation.memberName, invocation.positionalArguments, invocation.namedArguments).reflectee; }

### getField

```dart
InstanceMirror getField(Symbol fieldName)
```

调用一个获取器（getter）并返回其结果的镜像。

该获取器可以是字段的隐式获取器，也可以是用户自定义的获取器方法。

设 _o_ 为此镜像所反映的对象，设 _f_ 为 [fieldName] 所表示获取器的简单名称。

那么此方法会在一个能访问 _o_ 私有成员（如果 _o_ 是类或库）或 _o_ 所属类私有成员（其他情况）的作用域内，执行获取器调用 _o.f_。

如果此镜像是 [InstanceMirror]，且 [fieldName] 表示此对象上的某个实例方法，调用结果将是与该方法对应的闭包的实例镜像。

如果此镜像是 [LibraryMirror]，且 [fieldName] 表示相应库中的某个顶层方法，调用结果将是与该方法对应的闭包的实例镜像。

如果此镜像是 [ClassMirror]，且 [fieldName] 表示相应类中的某个静态方法，调用结果将是与该方法对应的闭包的实例镜像。

如果调用返回结果 _r_，此方法返回调用 [reflect]\(_r_\) 的结果。

如果调用导致编译错误，效果与遇到非反射式编译错误相同。

如果调用抛出了未被捕获的异常 _e_，此方法会抛出 _e_。

### invoke

```dart
InstanceMirror invoke(
  Symbol memberName,
  List<dynamic> positionalArguments, [
  Map<Symbol, dynamic> namedArguments = const <Symbol, dynamic>{},
])
```

调用指定名称的函数并返回其结果的镜像。

设 _o_ 为此镜像所反映的对象，设 _f_ 为 [memberName] 所表示成员的简单名称，设 _a1, ..., an_ 为 [positionalArguments] 的元素，设 _k1, ..., km_ 为 [namedArguments].keys 各元素所表示的标识符，设 _v1, ..., vm_ 为 [namedArguments].values 的元素。那么此方法会在一个能访问 _o_ 私有成员（如果 _o_ 是类或库）或 _o_ 所属类私有成员（其他情况）的作用域内，执行方法调用 _o.f(a1, ..., an, k1: v1, ..., km: vm)_。

如果调用返回结果 _r_，此方法返回调用 [reflect]\(_r_\) 的结果。

如果调用导致编译错误，效果与遇到非反射式编译错误相同。

如果调用抛出了未被捕获的异常 _e_，此方法会抛出 _e_。

### setField

```dart
InstanceMirror setField(Symbol fieldName, dynamic value)
```

调用一个设置器（setter）并返回其结果的镜像。

该设置器可以是非 final 字段的隐式设置器，也可以是用户自定义的设置器方法。

设 _o_ 为此镜像所反映的对象，设 _f_ 为 [fieldName] 所表示获取器的简单名称，设 _a_ 为绑定到 [value] 的对象。

那么此方法会在一个能访问 _o_ 私有成员（如果 _o_ 是类或库）或 _o_ 所属类私有成员（其他情况）的作用域内，执行设置器调用 _o.f = a_。

如果调用返回结果 _r_，此方法返回调用 [reflect]\([value]\) 的结果。

如果调用导致编译错误，效果与遇到非反射式编译错误相同。

如果调用抛出了未被捕获的异常 _e_，此方法会抛出 _e_。
