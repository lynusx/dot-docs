---
title: TypedefMirror
slug: TypedefMirror-class
---

[TypedefMirror] 表示 Dart 语言程序中的一个类型定义（typedef）。

## 实例属性

### referent

no setter
该类型定义所指向的类型。

如果此镜像所对应对象所指向的类型是函数类型 _F_，则结果将是反映 _F_ 的 [:FunctionTypeMirror:]，它是抽象的，并具有一个签名与 _F_ 对应的抽象方法 [:call:]。例如，[:void f(int):] 就是 [:typedef void f(int):] 所指向的类型。
