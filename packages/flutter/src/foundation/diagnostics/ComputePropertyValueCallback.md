---
title: ComputePropertyValueCallback
slug: ComputePropertyValueCallback-typedef
---

```dart
typedef ComputePropertyValueCallback<T> = T? Function()
```

计算属性值的函数签名。

若访问该属性会抛出异常，则此函数也可能抛出异常，调用方必须妥善处理这种情况。例如，访问某个属性可能触发一个断言，提示布局约束被违反。
