---
title: VariableMirror
slug: VariableMirror-class
---

[VariableMirror] 反映一个 Dart 语言变量声明。

## 实例属性

### isConst

no setter
如果此镜像所对应对象声明为 [:const:]，返回 [:true:]，否则返回 [:false:]。

### isExtensionMember

no setter
此镜像所对应对象是否为扩展成员？

### isExtensionTypeMember

no setter
此镜像所对应对象是否为扩展类型成员？

### isFinal

no setter
如果此镜像所对应对象是 final 变量，返回 [:true:]，否则返回 [:false:]。

### isStatic

no setter
如果此镜像所对应对象是静态变量，返回 [:true:]，否则返回 [:false:]。

就镜像库而言，顶层变量隐式地声明为静态。

### type

no setter
返回反映此对象类型的镜像。

## 操作符

### ==

```dart
bool operator ==(Object other)
```

判断此镜像是否等于 [other]。

当且仅当满足以下条件时相等：

1. [other] 是同一种类的镜像，且 2. [:simpleName == other.simpleName:] 并且 [:owner == other.owner:]。
