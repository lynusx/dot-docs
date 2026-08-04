---
title: JsonCyclicError
slug: JsonCyclicError-class
---

Reports that an object could not be stringified due to cyclic references.

An object that references itself cannot be serialized by [JsonCodec.encode]/[JsonEncoder.convert]. When the cycle is detected, a [JsonCyclicError] is thrown.

## 构造函数

### new

```dart
JsonCyclicError(super.object)
```

The first object that was detected as part of a cycle.

