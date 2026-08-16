---
title: FixedExtentScrollPhysics
slug: FixedExtentScrollPhysics-class
---

一种始终会精确停靠在某一项上、而不是停在滚动范围内任意位置的吸附物理效果（physics）。

其行为类似于老虎机的转轮，只是弹道模拟从不会过冲，若最终要停在某一项上，也只会在该项范围内回滚。

必须与使用 [FixedExtentScrollController] 的可滚动组件配合使用。

超出滚动范围时会交还给父级处理。

## 构造函数

### new

```dart
const FixedExtentScrollPhysics({ScrollPhysics? parent})
```

创建一个始终会停靠在某一项上的滚动物理效果。
