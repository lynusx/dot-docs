---
title: ImageStreamCompleterHandle
slug: ImageStreamCompleterHandle-class
---

一个不透明的句柄，即便某个 [ImageStreamCompleter] 失去了最后一个监听器，也能保持其存活。

要创建句柄，请使用 [ImageStreamCompleter.keepAlive]。

当图像缓存需要保持某个 completer 存活、但实际上并未订阅监听器时，或者当显示图像的组件需要临时取消订阅 completer、但未来可能重新订阅时（例如 [TickerMode] 发生变化时），这类句柄会很有用。

## 实例方法

### dispose

```dart
void dispose()
```

调用此方法，向 [ImageStreamCompleter] 表明：当它失去最后一个监听器时，现在可以将其销毁了。

每个对象只能调用此方法一次。
