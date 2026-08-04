---
title: LockState
slug: LockState-enum
---

Determines how the state of a lock key is used to accept a shortcut.

## 枚举值

### ignored
The lock key state is not used to determine [SingleActivator.accepts] result.

### locked
The lock key must be locked to trigger the shortcut.

### unlocked
The lock key must be unlocked to trigger the shortcut.

