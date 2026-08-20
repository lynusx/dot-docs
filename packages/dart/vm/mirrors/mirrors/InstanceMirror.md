---
title: InstanceMirror
slug: InstanceMirror-class
---

[InstanceMirror] 反映一个 Dart 语言对象的实例。

## 实例属性

### hasReflectee

no setter
[reflectee] 是否会返回此镜像所反映的实例。

在本地情形（反映同一 Isolate 中的实例）下始终为 true；而在远程情形下，只有当此镜像反映的是一个简单值时才为 true。

满足以下条件之一的值即为简单值：

- 该值为 [:null:]
- 该值的类型为 [num]
- 该值的类型为 [bool]
- 该值的类型为 [String]

### reflectee

no setter
如果 [InstanceMirror] 所反映的实例具有可用的本地引用，可通过此属性访问该实际实例。

如果在 [hasReflectee] 为 false 时访问 [reflectee]，将抛出异常。

### type

no setter
反映此对象类型的镜像。

返回反映此对象实际类的镜像。此对象的类可能与对该对象调用 [runtimeType] 所返回的对象不同。

## 操作符

### ==

```dart
bool operator ==(Object other)
```

判断此镜像是否等于 [other]。

当且仅当满足以下条件时相等：

1. [other] 是同一种类的镜像，且 2. 满足以下任一条件：

a. [hasReflectee] 为 true，且 [:identical(reflectee, other.reflectee):] 也为 true；或

b. 此镜像与 [other] 所反映的远程对象是同一个对象。
