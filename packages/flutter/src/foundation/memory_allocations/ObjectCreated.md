---
title: ObjectCreated
slug: ObjectCreated-class
---

An event that describes creation of an object.

## 构造函数

### new

```dart
ObjectCreated({
  required String library,
  required String className,
  required Object object,
})
```

Creates an instance of [ObjectCreated].

## 实例属性

### className
Name of the instrumented class.

### library
Name of the instrumented library.

The format of this parameter should be a library Uri. For example: `'package:flutter/rendering.dart'`.

