---
title: RestorableNum
slug: RestorableNum-class
---

一个知道如何存储和恢复 [num] 的 [RestorableProperty]。

{@template flutter.widgets.RestorableNum}
此属性当前的 [value] 会被存储在恢复数据中。在状态恢复过程中，该属性会被恢复为收集所依据的恢复数据时它所具有的值。

如果没有可用的恢复数据，[value] 会被初始化为构造函数中给定的 `defaultValue`。
{@endtemplate}

不建议直接使用更通用的 [RestorableNum]，而应考虑使用某个更具体的子类（例如用 [RestorableDouble] 存储 [double]，用 [RestorableInt] 存储 [int]）。

另请参阅：

- [RestorableNumN]，此类的可空版本。

## 构造函数

### new

```dart
RestorableNum(super.defaultValue)
```

创建一个 [RestorableNum]。

{@template flutter.widgets.RestorableNum.constructor}
如果没有可用的恢复数据来恢复此属性中的值，该属性将使用提供的 `defaultValue` 进行初始化。
{@endtemplate}
