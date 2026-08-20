---
title: ParameterMirror
slug: ParameterMirror-class
---

[ParameterMirror] 反映一个 Dart 形式参数声明。

## 实例属性

### defaultValue

no setter
返回可选参数的默认值。

返回可选参数默认值（编译期常量）的 [InstanceMirror]。如果未声明默认值，则默认为 `null`，并返回 `null` 的镜像。

对于必需参数，返回 `null`。

### hasDefaultValue

no setter
如果此镜像所对应对象已显式声明默认值，返回 [:true:]，否则返回 [:false:]。

### isNamed

no setter
如果此镜像所对应对象是命名参数，返回 [:true:]，否则返回 [:false:]。

### isOptional

no setter
如果此镜像所对应对象是可选参数，返回 [:true:]，否则返回 [:false:]。

### type

no setter
反映此参数类型的镜像。
