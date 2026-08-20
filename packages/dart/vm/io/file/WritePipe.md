---
title: WritePipe
slug: WritePipe-class
---

由 [Pipe.create] 创建的 [Pipe] 的“写”端。

```dart
final pipe = await Pipe.create();
pipe.write.add("Hello World!".codeUnits);
await pipe.write.flush();
await pipe.write.close();
```
