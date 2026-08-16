---
title: PageStorageBucket
slug: PageStorageBucket-class
---

与应用中某个页面关联的存储桶。

适用于存储需要在页面导航之间持久保留的、按页面区分的状态。

## 实例方法

### readState

```dart
dynamic readState(BuildContext context, {Object? identifier})
```

使用指定的标识符，或根据给定 context 计算出的标识符，从此页面存储桶中读取数据。计算出的标识符基于从 context 到拥有此页面存储桶的 [PageStorage] 组件路径中所找到的 [PageStorageKey]。

如果未提供显式标识符，且没有找到任何 [PageStorageKey]，则返回 null。

### writeState

```dart
void writeState(
  BuildContext context,
  dynamic data, {
  Object? identifier,
})
```

使用指定的标识符，或根据给定 context 计算出的标识符，将给定的数据写入此页面存储桶。计算出的标识符基于从 context 到拥有此页面存储桶的 [PageStorage] 组件路径中所找到的 [PageStorageKey]。

如果未提供显式标识符，且没有找到任何 [PageStorageKey]，则不会保存该 `data`。
