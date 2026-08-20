---
title: LibraryMirror
slug: LibraryMirror-class
---

[LibraryMirror] 反映一个 Dart 语言库，提供对该库的变量、函数和类的访问。

## 实例属性

### declarations

no setter
返回该库中实际给出的声明的不可变映射。

此映射包括该库中实际声明的所有常规方法、获取器、设置器、字段、类和类型定义。映射以声明的简单名称作为键。

### libraryDependencies

no setter
返回此库中导入（import）和导出（export）的列表。

### uri

no setter
该库的绝对 URI。

## 操作符

### ==

```dart
bool operator ==(Object other)
```

判断此镜像是否等于 [other]。

当且仅当满足以下条件时相等：

1. [other] 是同一种类的镜像，且 2. 此镜像所反映的库与 [other] 所反映的库是同一 Isolate 中的同一个库。
