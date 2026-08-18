---
title: MethodMirror
slug: MethodMirror-class
---

A [MethodMirror] reflects a Dart language function, method, constructor, getter, or setter.

## 实例属性

### constructorName

no setter
The constructor name for named constructors and factory methods.

For unnamed constructors, this is the empty string. For non-constructors, this is the empty string.

For example, [:'bar':] is the constructor name for constructor [:Foo.bar:] of type [:Foo:].

### isAbstract

no setter
Is the reflectee abstract?

### isConstConstructor

no setter
Is the reflectee a const constructor?

### isConstructor

no setter
Is the reflectee a constructor?

### isExtensionMember

no setter
Is the reflectee an extension method?

### isExtensionTypeMember

no setter
Is the reflectee an extension type method?

### isFactoryConstructor

no setter
Is the reflectee a factory constructor?

### isGenerativeConstructor

no setter
Is the reflectee a generative constructor?

### isGetter

no setter
Is the reflectee a getter?

### isOperator

no setter
Is the reflectee an operator?

### isRedirectingConstructor

no setter
Is the reflectee a redirecting constructor?

### isRegularMethod

no setter
Is the reflectee a regular function or method?

A function or method is regular if it is not a getter, setter, or constructor. Note that operators, by this definition, are regular methods.

### isSetter

no setter
Is the reflectee a setter?

### isStatic

no setter
A function is considered non-static iff it is permitted to refer to 'this'.

Note that generative constructors are considered non-static, whereas factory constructors are considered static.

### isSynthetic

no setter
Returns true if the reflectee is synthetic, and returns false otherwise.

A reflectee is synthetic if it is a getter or setter implicitly introduced for a field or Type, or if it is a constructor that was implicitly introduced as a default constructor or as part of a mixin application.

### parameters

no setter
A list of mirrors on the parameters for the reflectee.

### returnType

no setter
A mirror on the return type for the reflectee.

### source

no setter
The source code for the reflectee, if available. Otherwise null.

## 操作符

### ==

```dart
bool operator ==(Object other)
```

Whether this mirror is equal to [other].

The equality holds if and only if

1. [other] is a mirror of the same kind, and 2. [:simpleName == other.simpleName:] and [:owner == other.owner:].
