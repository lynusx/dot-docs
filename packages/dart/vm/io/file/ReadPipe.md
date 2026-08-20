---
title: ReadPipe
slug: ReadPipe-class
---

由 [Pipe.create] 创建的 [Pipe] 的“读”端。

该读取流会持续监听，直到该管道的“写”端（即 [Pipe.write]）关闭为止。

```dart
final pipe = await Pipe.create();
pipe.read.transform(utf8.decoder).listen((data) {
  print(data);
}, onDone: () => print('Done'));
```
