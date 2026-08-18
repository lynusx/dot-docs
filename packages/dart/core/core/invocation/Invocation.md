---
title: Invocation
slug: Invocation-class
---

对对象上某次成员调用的表示。

当一个对象不支持对它尝试进行的成员调用时，此类型的对象会被传给 [Object.noSuchMethod]。

## 构造函数

### genericMethod

```dart
Invocation.genericMethod(
  Symbol memberName,
  Iterable<Type>? typeArguments,
  Iterable<Object?>? positionalArguments, [
  Map<Symbol, Object?>? namedArguments,
])
```

创建一个对应泛型方法调用的 invocation。

如果 [typeArguments] 为 `null` 或为空，此构造函数等效于用其余参数调用 [Invocation.method]。所有单个类型参数都必须非空。

如果省略命名参数，则默认没有命名参数。

### getter

```dart
Invocation.getter(Symbol name)
```

创建一个对应获取器调用的 invocation。

### method

```dart
Invocation.method(
  Symbol memberName,
  Iterable<Object?>? positionalArguments, [
  Map<Symbol, Object?>? namedArguments,
])
```

创建一个对应方法调用的 invocation。

该方法调用没有类型参数。如果省略命名参数，则默认没有命名参数。

### setter

```dart
Invocation.setter(Symbol memberName, Object? argument)
```

创建一个对应设置器调用的 invocation。

此构造函数接受任意 [Symbol] 作为 [memberName]，但请记住，_实际的设置器名称_ 以 `=` 结尾，因此对应 `object.member = value` 的 invocation 是：

```dart
Invocation.setter(const Symbol("member="), value)
```

## 实例属性

### isAccessor

no setter
此调用是否为获取器调用或设置器调用。

### isGetter

no setter
此调用是否为获取器调用。如果是，三种类型的参数列表都为空。

### isMethod

no setter
此调用是否为方法调用。

### isSetter

no setter
此调用是否为设置器调用。

如果是，[positionalArguments] 恰好包含一个位置参数，[namedArguments] 为空，typeArguments 也为空。

### memberName

no setter
被调用成员的名称。

### namedArguments

no setter
此调用命名参数的一个不可修改视图。

如果该成员是获取器、设置器或运算符，命名参数映射始终为空。

### positionalArguments

no setter
此调用位置参数的一个不可修改视图。

如果该成员是获取器，位置参数列表始终为空。

### typeArguments

no setter
此调用类型参数的一个不可修改视图。

如果该成员是获取器、设置器或运算符，类型参数列表始终为空。
