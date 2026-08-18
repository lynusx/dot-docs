---
title: ZoneSpecification
slug: ZoneSpecification-class
---

A parameter object with custom zone function handlers for [Zone.fork].

A zone specification is a parameter object passed to [Zone.fork] and any underlying [ForkHandler] custom implementations. The individual handlers, if set to a non-null value, will be the implementation of the corresponding [Zone] methods for a forked zone created using this zone specification.

Handlers have the same signature as the same-named methods on [Zone], but receive three additional arguments:

1. The zone the handlers are attached to (the "self" zone). This is the zone created by [Zone.fork] where the handler is passed as part of the zone delegation. 2. A [ZoneDelegate] to the parent zone. 3. The "current" zone at the time the request was made. The self zone is always a parent zone of the current zone.

Handlers can either stop propagating the request (by simply not calling the parent handler), or forward to the parent zone, potentially modifying the arguments on the way.

## 构造函数

### new

```dart
const ZoneSpecification({
  HandleUncaughtErrorHandler? handleUncaughtError,
  RunHandler? run,
  RunUnaryHandler? runUnary,
  RunBinaryHandler? runBinary,
  RegisterCallbackHandler? registerCallback,
  RegisterUnaryCallbackHandler? registerUnaryCallback,
  RegisterBinaryCallbackHandler? registerBinaryCallback,
  ErrorCallbackHandler? errorCallback,
  ScheduleMicrotaskHandler? scheduleMicrotask,
  CreateTimerHandler? createTimer,
  CreatePeriodicTimerHandler? createPeriodicTimer,
  PrintHandler? print,
  ForkHandler? fork,
})
```

Creates a specification with the provided handlers.

If the [handleUncaughtError] is provided, the new zone will be a new "error zone" which will prevent errors from flowing into other error zones (see [Zone.errorZone], [Zone.inSameErrorZone]).

### from

```dart
ZoneSpecification.from(
  ZoneSpecification other, {
  HandleUncaughtErrorHandler? handleUncaughtError,
  RunHandler? run,
  RunUnaryHandler? runUnary,
  RunBinaryHandler? runBinary,
  RegisterCallbackHandler? registerCallback,
  RegisterUnaryCallbackHandler? registerUnaryCallback,
  RegisterBinaryCallbackHandler? registerBinaryCallback,
  ErrorCallbackHandler? errorCallback,
  ScheduleMicrotaskHandler? scheduleMicrotask,
  CreateTimerHandler? createTimer,
  CreatePeriodicTimerHandler? createPeriodicTimer,
  PrintHandler? print,
  ForkHandler? fork,
})
```

Creates a specification from [other] and provided handlers.

The created zone specification has the handlers of [other] and any individually provided handlers. If a handler is provided both through [other] and individually, the individually provided handler overrides the one from [other].

## 实例属性

### createPeriodicTimer

A custom [Zone.createPeriodicTimer] implementation for a new zone.

### createTimer

A custom [Zone.createTimer] implementation for a new zone.

### errorCallback

A custom [Zone.errorCallback] implementation for a new zone.

### fork

A custom [Zone.handleUncaughtError] implementation for a new zone.

### handleUncaughtError

A custom [Zone.handleUncaughtError] implementation for a new zone.

### print

A custom [Zone.print] implementation for a new zone.

### registerBinaryCallback

A custom [Zone.registerBinaryCallback] implementation for a new zone.

### registerCallback

A custom [Zone.registerCallback] implementation for a new zone.

### registerUnaryCallback

A custom [Zone.registerUnaryCallback] implementation for a new zone.

### run

A custom [Zone.run] implementation for a new zone.

### runBinary

A custom [Zone.runBinary] implementation for a new zone.

### runUnary

A custom [Zone.runUnary] implementation for a new zone.

### scheduleMicrotask

A custom [Zone.scheduleMicrotask] implementation for a new zone.
