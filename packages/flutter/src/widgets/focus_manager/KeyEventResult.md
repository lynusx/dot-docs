---
title: KeyEventResult
slug: KeyEventResult-enum
---

An enum that describes how to handle a key event handled by a [FocusOnKeyCallback] or [FocusOnKeyEventCallback].

## 枚举值

### handled
The key event has been handled, and the event should not be propagated to other key event handlers.

### ignored
The key event has not been handled, and the event should continue to be propagated to other key event handlers, even non-Flutter ones.

### skipRemainingHandlers
The key event has not been handled, but the key event should not be propagated to other key event handlers.

It will be returned to the platform embedding to be propagated to text fields and non-Flutter key event handlers on the platform.

