---
title: SliverOverlapAbsorber
slug: SliverOverlapAbsorber-class
---

一个包裹另一个 sliver 的 sliver，会强制将自身的布局范围视为重叠部分。

子级 `sliver` 请求的重叠量与该组件报告的重叠量之间的差值——称为 _被吸收的重叠量（absorbed overlap）_——会被报告给 [SliverOverlapAbsorberHandle]，后者通常会被传递给一个 [SliverOverlapInjector]。

另请参阅：

- [NestedScrollView]：其文档中有展示如何使用该组件的示例代码。

## 构造函数

### new

```dart
const SliverOverlapAbsorber({
  Key? key,
  required SliverOverlapAbsorberHandle handle,
  Widget? sliver,
})
```

创建一个会吸收重叠部分、并将其报告给 [SliverOverlapAbsorberHandle] 的 sliver。

## 实例属性

### handle

记录被吸收的重叠量的对象。

同一个 [SliverOverlapAbsorberHandle] 在同一时刻只能分配给一个 [SliverOverlapAbsorber]。
