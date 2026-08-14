---
title: ObjectCreated
slug: ObjectCreated-class
---

描述对象创建的事件。

## 构造函数

### new

```dart
ObjectCreated({
  required String library,
  required String className,
  required Object object,
})
```

创建一个 [ObjectCreated] 实例。

## 实例属性

### className

被插桩类的名称。

### library

被插桩库的名称。

此参数的格式应为库的 URI。例如：`'package:flutter/rendering.dart'`。
