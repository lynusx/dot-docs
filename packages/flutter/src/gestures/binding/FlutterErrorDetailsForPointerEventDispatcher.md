---
title: FlutterErrorDetailsForPointerEventDispatcher
slug: FlutterErrorDetailsForPointerEventDispatcher-class
---

Variant of [FlutterErrorDetails] with extra fields for the gesture library's binding's pointer event dispatcher ([GestureBinding.dispatchEvent]).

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

Creates a [FlutterErrorDetailsForPointerEventDispatcher] object with the given arguments setting the object's properties.

The gesture library calls this constructor when catching an exception that will subsequently be reported using [FlutterError.onError].

## 实例属性

### event
The pointer event that was being routed when the exception was raised.

### hitTestEntry
The hit test result entry for the object whose handleEvent method threw the exception. May be null if no hit test entry is associated with the event (e.g. [PointerHoverEvent]s, [PointerAddedEvent]s, and [PointerRemovedEvent]s).

The target object itself is given by the [HitTestEntry.target] property of the hitTestEntry object.

