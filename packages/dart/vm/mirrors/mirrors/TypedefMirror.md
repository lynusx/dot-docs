---
title: TypedefMirror
slug: TypedefMirror-class
---

A [TypedefMirror] represents a typedef in a Dart language program.

## 实例属性

### referent

no setter
The defining type for this typedef.

If the type referred to by the reflectee is a function type _F_, the result will be [:FunctionTypeMirror:] reflecting _F_ which is abstract and has an abstract method [:call:] whose signature corresponds to _F_. For instance [:void f(int):] is the referent for [:typedef void f(int):].
