---
title: FlutterMemoryAllocations
slug: FlutterMemoryAllocations-class
---

An interface for listening to object lifecycle events.

If [kFlutterMemoryAllocationsEnabled] is true, [FlutterMemoryAllocations] listens to creation and disposal events for disposable objects in Flutter Framework. To dispatch other events objects, invoke [FlutterMemoryAllocations.dispatchObjectEvent].

Use this class with condition `kFlutterMemoryAllocationsEnabled`, to make sure not to increase size of the application by the code of the class, if memory allocations are disabled.

The class is optimized for massive event flow and small number of added or removed listeners.

## 静态属性

### instance
The shared instance of [FlutterMemoryAllocations].

Only call this when [kFlutterMemoryAllocationsEnabled] is true.

## 实例属性

### hasListeners
no setter
Return true if there are listeners.

If there is no listeners, the app can save on creating the event object.

Only call this when [kFlutterMemoryAllocationsEnabled] is true.

## 实例方法

### addListener

```dart
void addListener(ObjectEventListener listener)
```

Register a listener that is called every time an object event is dispatched.

Listeners can be removed with [removeListener].

Only call this when [kFlutterMemoryAllocationsEnabled] is true.

### dispatchObjectCreated

```dart
void dispatchObjectCreated({
  required String library,
  required String className,
  required Object object,
})
```

Create [ObjectCreated] and invoke [dispatchObjectEvent] if there are listeners.

This method is more efficient than [dispatchObjectEvent] if the event object is not created yet.

### dispatchObjectDisposed

```dart
void dispatchObjectDisposed({required Object object})
```

Create [ObjectDisposed] and invoke [dispatchObjectEvent] if there are listeners.

This method is more efficient than [dispatchObjectEvent] if the event object is not created yet.

### dispatchObjectEvent

```dart
void dispatchObjectEvent(ObjectEvent event)
```

Dispatch a new object event to listeners.

Exceptions thrown by listeners will be caught and reported using [FlutterError.reportError].

Listeners added during an event dispatching, will start being invoked for next events, but will be skipped for this event.

Listeners, removed during an event dispatching, will not be invoked after the removal.

Only call this when [kFlutterMemoryAllocationsEnabled] is true.

### removeListener

```dart
void removeListener(ObjectEventListener listener)
```

Stop calling the given listener every time an object event is dispatched.

Listeners can be added with [addListener].

Only call this when [kFlutterMemoryAllocationsEnabled] is true.

