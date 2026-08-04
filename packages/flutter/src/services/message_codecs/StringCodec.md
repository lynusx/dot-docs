---
title: StringCodec
slug: StringCodec-class
---

[MessageCodec] with UTF-8 encoded String messages.

On Android, messages will be represented using `java.util.String`. On iOS, messages will be represented using `NSString`.

## 构造函数

### new

```dart
const StringCodec()
```

Creates a [MessageCodec] with UTF-8 encoded String messages.

