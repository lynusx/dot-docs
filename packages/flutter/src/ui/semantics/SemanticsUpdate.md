---
title: SemanticsUpdate
slug: SemanticsUpdate-class
---

An opaque object representing a batch of semantics updates.

To create a SemanticsUpdate object, use a [SemanticsUpdateBuilder].

Semantics updates can be applied to the system's retained semantics tree using the [PlatformDispatcher.updateSemantics] method.

## 实例方法

### dispose

```dart
void dispose()
```

Releases the resources used by this semantics update.

After calling this function, the semantics update is cannot be used further.

This can't be a leaf call because the native function calls Dart API (Dart_SetNativeInstanceField).

