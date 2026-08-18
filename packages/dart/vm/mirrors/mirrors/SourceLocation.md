---
title: SourceLocation
slug: SourceLocation-class
---

A [SourceLocation] describes the span of an entity in Dart source code.

## 实例属性

### column

no setter
The 1-based column number for this source location.

A value of 0 means that the column number is unknown.

### line

no setter
The 1-based line number for this source location.

A value of 0 means that the line number is unknown.

### sourceUri

no setter
Returns the URI where the source originated.
