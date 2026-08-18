---
title: identityHashCode
slug: identityHashCode-function
---

```dart
int identityHashCode(Object? object)
```

[object] 的身份哈希码。

返回该对象原本的 [Object.hashCode] 所会返回的值，即使 `hashCode` 已被重写。

此哈希码与 [identical] 兼容，这意味着对于任何 _非记录（non-record）_ 对象，在单次程序运行期间，每次传入相同的参数，都保证得到相同的结果。

[Record]（记录）的身份哈希码是未定义的，因为记录没有保证持久的标识。记录值的标识及其身份哈希码可能随时发生变化。

```dart import:dart:collection
var identitySet = HashSet(equals: identical, hashCode: identityHashCode);
var dt1 = DateTime.now();
var dt2 = DateTime.fromMicrosecondsSinceEpoch(dt1.microsecondsSinceEpoch);
assert(dt1 == dt2);
identitySet.add(dt1);
print(identitySet.contains(dt1)); // true
print(identitySet.contains(dt2)); // false
```
