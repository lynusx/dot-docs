---
title: FlutterMemoryAllocations
slug: FlutterMemoryAllocations-class
---

用于监听对象生命周期事件的接口。

如果 [kFlutterMemoryAllocationsEnabled] 为 true，[FlutterMemoryAllocations] 会监听 Flutter 框架中可释放对象的创建和释放事件。如需分发其他事件对象，请调用 [FlutterMemoryAllocations.dispatchObjectEvent]。

使用此类时应配合 `kFlutterMemoryAllocationsEnabled` 条件判断，以确保在内存分配监听被禁用时，该类的代码不会增加应用体积。

该类针对海量事件流和少量监听器增删场景做了优化。

## 静态属性

### instance

[FlutterMemoryAllocations] 的共享实例。

仅在 [kFlutterMemoryAllocationsEnabled] 为 true 时调用此项。

## 实例属性

### hasListeners

无 setter
如果存在监听器，返回 true。

如果没有监听器，应用可以省去创建事件对象的开销。

仅在 [kFlutterMemoryAllocationsEnabled] 为 true 时调用此项。

## 实例方法

### addListener

```dart
void addListener(ObjectEventListener listener)
```

注册一个监听器，每当有对象事件分发时都会调用它。

可以使用 [removeListener] 移除监听器。

仅在 [kFlutterMemoryAllocationsEnabled] 为 true 时调用此项。

### dispatchObjectCreated

```dart
void dispatchObjectCreated({
  required String library,
  required String className,
  required Object object,
})
```

创建 [ObjectCreated]，如果存在监听器，则调用 [dispatchObjectEvent]。

如果事件对象尚未创建，此方法比 [dispatchObjectEvent] 更高效。

### dispatchObjectDisposed

```dart
void dispatchObjectDisposed({required Object object})
```

创建 [ObjectDisposed]，如果存在监听器，则调用 [dispatchObjectEvent]。

如果事件对象尚未创建，此方法比 [dispatchObjectEvent] 更高效。

### dispatchObjectEvent

```dart
void dispatchObjectEvent(ObjectEvent event)
```

向监听器分发一个新的对象事件。

监听器抛出的异常会被捕获，并通过 [FlutterError.reportError] 报告。

在事件分发过程中新增的监听器，会从下一个事件开始被调用，但不会处理当前这个事件。

在事件分发过程中被移除的监听器，移除后将不再被调用。

仅在 [kFlutterMemoryAllocationsEnabled] 为 true 时调用此项。

### removeListener

```dart
void removeListener(ObjectEventListener listener)
```

停止在每次对象事件分发时调用给定的监听器。

可以使用 [addListener] 添加监听器。

仅在 [kFlutterMemoryAllocationsEnabled] 为 true 时调用此项。
