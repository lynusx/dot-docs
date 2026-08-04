---
title: MultiStreamController
slug: MultiStreamController-class
---

An enhanced stream controller provided by [Stream.multi].

Acts like a normal asynchronous controller, but also allows adding events synchronously. As with any synchronous event delivery, the sender should be very careful to not deliver events at times when a new listener might not be ready to receive them. That usually means only delivering events synchronously in response to other asynchronous events, because that is a time when an asynchronous event could happen.

## 实例方法

### addErrorSync

```dart
void addErrorSync(Object error, [StackTrace? stackTrace])
```

Adds and delivers an error event.

Adds an error like [addError] and attempts to deliver it immediately. Delivery can be delayed if other previously added events are still pending delivery, if the subscription is paused, or if the subscription isn't listening yet.

### addSync

```dart
void addSync(T value)
```

Adds and delivers an event.

Adds an event like [add] and attempts to deliver it immediately. Delivery can be delayed if other previously added events are still pending delivery, if the subscription is paused, or if the subscription isn't listening yet.

### closeSync

```dart
void closeSync()
```

Closes the controller and delivers a done event.

Closes the controller like [close] and attempts to deliver a "done" event immediately. Delivery can be delayed if other previously added events are still pending delivery, if the subscription is paused, or if the subscription isn't listening yet. If it's necessary to know whether the "done" event has been delivered, [done] future will complete when that has happened.

