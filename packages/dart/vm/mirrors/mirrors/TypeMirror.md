---
title: TypeMirror
slug: TypeMirror-class
---

[TypeMirror] 反映一个 Dart 语言的类、类型定义（typedef）、函数类型或类型变量。

## 实例属性

### hasReflectedType

no setter
如果此镜像反映的是 dynamic、非泛型的类或类型定义，或是当前 Isolate 中已实例化的泛型类或类型定义，返回 true，否则返回 false。

### isOriginalDeclaration

no setter
这是否是该类型的原始声明？

对大多数类而言，它们本身就是自己的原始声明。但对于泛型类，原始类声明（具有未绑定的类型变量）与泛型类的实例化（具有已绑定的类型变量）之间是有区别的。

### originalDeclaration

no setter
反映此类型原始声明的镜像。

对大多数类而言，它们本身就是自己的原始声明。但对于泛型类，原始类声明（具有未绑定的类型变量）与泛型类的实例化（具有已绑定的类型变量）之间是有区别的。

### reflectedType

no setter
如果 [:hasReflectedType:] 返回 true，则返回对应的 [Type]，否则抛出 [UnsupportedError]。

### typeArguments

no setter
一个不可变列表，包含此类型所有类型参数的镜像。

如果此对象是某个泛型类的一次调用，类型参数就是其类型形参的绑定值。如果此对象是某个泛型的原始声明，则它没有类型参数，此方法返回空列表。如果此对象不是泛型，同样没有类型参数，此方法返回空列表。

此列表保留类型变量的声明顺序。

### typeVariables

no setter
一个不可变列表，包含此类型所有类型变量的镜像。

如果此类型是泛型声明，或是泛型声明的一次调用，返回的列表将包含原始声明中所声明的各类型变量的镜像，否则返回的列表为空。

此列表保留类型变量的声明顺序。

## 实例方法

### isAssignableTo

```dart
bool isAssignableTo(TypeMirror other)
```

检查可赋值关系，在语言规范中记为 `<=>`。

这是在检查模式（checked mode）下用于赋值判断的类型关系。

### isSubtypeOf

```dart
bool isSubtypeOf(TypeMirror other)
```

检查子类型关系，在语言规范中记为 `<:`。

这是 `is` 类型判断所使用的类型关系。
