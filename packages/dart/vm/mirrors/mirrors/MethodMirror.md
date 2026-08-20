---
title: MethodMirror
slug: MethodMirror-class
---

[MethodMirror] 反映一个 Dart 语言函数、方法、构造函数、获取器或设置器。

## 实例属性

### constructorName

no setter
命名构造函数和工厂方法的构造函数名。

对于无名构造函数，此值为空字符串。对于非构造函数，此值同样为空字符串。

例如，[:'bar':] 是类型 [:Foo:] 的构造函数 [:Foo.bar:] 的构造函数名。

### isAbstract

no setter
此对象是否为抽象的？

### isConstConstructor

no setter
此对象是否为 const 构造函数？

### isConstructor

no setter
此对象是否为构造函数？

### isExtensionMember

no setter
此对象是否为扩展方法？

### isExtensionTypeMember

no setter
此对象是否为扩展类型方法？

### isFactoryConstructor

no setter
此对象是否为工厂构造函数？

### isGenerativeConstructor

no setter
此对象是否为生成式构造函数？

### isGetter

no setter
此对象是否为获取器？

### isOperator

no setter
此对象是否为运算符？

### isRedirectingConstructor

no setter
此对象是否为重定向构造函数？

### isRegularMethod

no setter
此对象是否为常规函数或方法？

如果一个函数或方法既不是获取器、设置器，也不是构造函数，则它是常规的。请注意，按此定义，运算符属于常规方法。

### isSetter

no setter
此对象是否为设置器？

### isStatic

no setter
当且仅当某函数允许引用 'this' 时，该函数被视为非静态的。

请注意，生成式构造函数被视为非静态，而工厂构造函数被视为静态。

### isSynthetic

no setter
如果此对象是合成的，返回 true，否则返回 false。

如果一个对象是为某个字段或 Type 隐式引入的获取器或设置器，或者是作为默认构造函数或混入应用的一部分隐式引入的构造函数，则该对象是合成的。

### parameters

no setter
此对象各参数的镜像列表。

### returnType

no setter
反映此对象返回类型的镜像。

### source

no setter
此对象的源代码（如果可用），否则为 null。

## 操作符

### ==

```dart
bool operator ==(Object other)
```

判断此镜像是否等于 [other]。

当且仅当满足以下条件时相等：

1. [other] 是同一种类的镜像，且 2. [:simpleName == other.simpleName:] 并且 [:owner == other.owner:]。
