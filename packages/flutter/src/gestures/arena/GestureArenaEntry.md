---
title: GestureArenaEntry
slug: GestureArenaEntry-class
---

An interface to pass information to an arena.

A given [GestureArenaMember] can have multiple entries in multiple arenas with different pointer ids.

## 实例方法

### resolve

```dart
void resolve(GestureDisposition disposition)
```

Call this member to claim victory (with accepted) or admit defeat (with rejected).

It's fine to attempt to resolve a gesture recognizer for an arena that is already resolved.

