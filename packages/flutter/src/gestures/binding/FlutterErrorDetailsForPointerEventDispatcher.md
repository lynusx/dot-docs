---
title: FlutterErrorDetailsForPointerEventDispatcher
slug: FlutterErrorDetailsForPointerEventDispatcher-class
---

[FlutterErrorDetails] 的一个变体，为手势库绑定的指针事件分发器（[GestureBinding.dispatchEvent]）提供了额外的字段。

## 构造函数

### new

```dart
const FlutterErrorDetailsForPointerEventDispatcher({
  required Object exception,
  StackTrace? stack,
  String? library,
  DiagnosticsNode? context,
  PointerEvent? event,
  HitTestEntry? hitTestEntry,
  InformationCollector? informationCollector,
  bool silent,
})
```

使用给定参数创建一个 [FlutterErrorDetailsForPointerEventDispatcher] 对象，并设置该对象的属性。

手势库在捕获到随后将通过 [FlutterError.onError] 报告的异常时，会调用此构造函数。

## 实例属性

### event

异常被抛出时，正在被路由的指针事件。

### hitTestEntry

其 handleEvent 方法抛出异常的对象所对应的命中测试结果条目。如果该事件没有关联的命中测试条目（例如 [PointerHoverEvent]、[PointerAddedEvent] 和 [PointerRemovedEvent]），则该值可能为 null。

目标对象本身由 hitTestEntry 对象的 [HitTestEntry.target] 属性给出。
