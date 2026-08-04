---
title: SemanticsEvent
slug: SemanticsEvent-class
---

An event sent by the application to notify interested listeners that something happened to the user interface (e.g. a view scrolled).

These events are usually interpreted by assistive technologies to give the user additional clues about the current state of the UI.

## 构造函数

### new

```dart
const SemanticsEvent(String type)
```

Initializes internal fields.

[type] is a string that identifies this class of [SemanticsEvent]s.

## 实例属性

### type
The type of this event.

The type is used by the engine to translate this event into the appropriate native event (`UIAccessibility*Notification` on iOS and `AccessibilityEvent` on Android).

## 实例方法

### getDataMap

```dart
Map<String, dynamic> getDataMap()
```

Returns the event's data object.

### toMap

```dart
Map<String, dynamic> toMap({int? nodeId})
```

Converts this event to a Map that can be encoded with [StandardMessageCodec].

[nodeId] is the unique identifier of the semantics node associated with the event, or null if the event is not associated with a semantics node.

