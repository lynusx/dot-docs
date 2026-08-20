---
title: TypeVariableMirror
slug: TypeVariableMirror-class
---

[TypeVariableMirror] 表示泛型类型的一个类型参数。

## 实例属性

### isStatic

no setter
此镜像所对应对象是否为静态？

就镜像库而言，类型变量被视为非静态。

### upperBound

no setter
反映此类型变量上界类型的镜像。

## 操作符

### ==

```dart
bool operator ==(Object other)
```

判断 [other] 是否与此镜像反映的是同一个类型变量的 [TypeVariableMirror]。

当且仅当满足以下条件时相等：

1. [other] 是同一种类的镜像，且 2. [:simpleName == other.simpleName:] 并且 [:owner == other.owner:]。
