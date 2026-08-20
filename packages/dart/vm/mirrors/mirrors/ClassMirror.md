---
title: ClassMirror
slug: ClassMirror-class
---

[ClassMirror] 反映一个 Dart 语言的类。

## 实例属性

### declarations

no setter
返回该类声明中实际给出的声明的不可变映射。

此映射包括该类中实际声明的所有常规方法、获取器、设置器、字段、构造函数和类型变量。静态成员和实例成员均包含在内，但不包含继承的成员。映射以声明的简单名称作为键。

此映射不包含继承的成员。

### instanceMembers

no setter
返回该类实例的方法、获取器和设置器的映射。

其目的是捕获构成实例 API 的那些成员。因此字段不包含在内，但由字段隐式引入的获取器和设置器包含在内。此映射既包括继承而来的方法、获取器和设置器，也包括该类自身引入的方法、获取器和设置器。

映射以成员的简单名称作为键。

### isAbstract

no setter
此对象是否为抽象的？

### isEnum

no setter
此对象是否为枚举？

### mixin

no setter
此类的混入。

如果此类是形如 S with M 的混入应用的结果，返回反映 M 的类镜像；否则返回反映此对象自身的类镜像。

### staticMembers

no setter
返回该类的静态方法、获取器和设置器的映射。

其目的是捕获构成类 API 的那些成员。因此字段不包含在内，但由字段隐式引入的获取器和设置器包含在内。

映射以成员的简单名称作为键。

### superclass

no setter
反映此对象超类的镜像。

如果此类型是 [:Object:]，超类将为 null。

### superinterfaces

no setter
反映此对象各超接口的镜像列表。

## 实例方法

### isSubclassOf

```dart
bool isSubclassOf(ClassMirror other)
```

返回接收者所表示的类是否为参数所表示的类的子类。

请注意，子类关系是自反的。

### newInstance

```dart
InstanceMirror newInstance(
  Symbol constructorName,
  List<dynamic> positionalArguments, [
  Map<Symbol, dynamic> namedArguments = const <Symbol, dynamic>{},
])
```

调用指定名称的构造函数并返回其结果的镜像。

设 _c_ 为此镜像所反映的类，设 _a1, ..., an_ 为 [positionalArguments] 的元素，设 _k1, ..., km_ 为 [namedArguments].keys 各元素所表示的标识符，设 _v1, ..., vm_ 为 [namedArguments].values 的元素。

如果 [constructorName] 是由空字符串创建的，那么此方法会在一个能访问 _c_ 私有成员的作用域内，执行实例创建表达式 _new c(a1, ..., an, k1: v1, ..., km: vm)_。

否则，设 _f_ 为 [constructorName] 所表示构造函数的简单名称，那么此方法会在一个能访问 _c_ 私有成员的作用域内，执行实例创建表达式 _new c.f(a1, ..., an, k1: v1, ..., km: vm)_。

无论哪种情况：

- 如果该表达式求值得到结果 _r_，此方法返回调用 [reflect]\(_r_\) 的结果。
- 如果对该表达式求值导致编译错误，效果与遇到非反射式编译错误相同。
- 如果对该表达式求值抛出了未被捕获的异常 _e_，此方法会抛出 _e_。

## 操作符

### ==

```dart
bool operator ==(Object other)
```

判断此镜像是否等于 [other]。

当且仅当满足以下条件时相等：

1. [other] 是同一种类的镜像，且 2. 此镜像与 [other] 反映的是同一个类。

请注意，如果被反映的类是某个泛型类的一次调用，条件 2 意味着被反映的类与 [other] 具有相同的类型参数。
