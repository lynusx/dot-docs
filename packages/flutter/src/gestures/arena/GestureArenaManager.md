---
title: GestureArenaManager
slug: GestureArenaManager-class
---

Used for disambiguating the meaning of sequences of pointer events.

{@youtube 560 315 https://www.youtube.com/watch?v=Q85LBtBdi0U}

The first member to accept or the last member to not reject wins.

See <https://flutter.dev/to/gesture-disambiguation> for more information about the role this class plays in the gesture system.

To debug problems with gestures, consider using [debugPrintGestureArenaDiagnostics].

## 实例方法

### add

```dart
GestureArenaEntry add(int pointer, GestureArenaMember member)
```

Adds a new member (e.g., gesture recognizer) to the arena.

### close

```dart
void close(int pointer)
```

Prevents new members from entering the arena.

Called after the framework has finished dispatching the pointer down event.

### hold

```dart
void hold(int pointer)
```

Prevents the arena from being swept.

Typically, a winner is chosen in an arena after all the other [PointerUpEvent] processing by [sweep]. If a recognizer wishes to delay resolving an arena past [PointerUpEvent], the recognizer can [hold] the arena open using this function. To release such a hold and let the arena resolve, call [release].

See also:

- [sweep]
- [release]

### release

```dart
void release(int pointer)
```

Releases a hold, allowing the arena to be swept.

If a sweep was attempted on a held arena, the sweep will be done on release.

See also:

- [sweep]
- [hold]

### sweep

```dart
void sweep(int pointer)
```

Forces resolution of the arena, giving the win to the first member.

Sweep is typically after all the other processing for a [PointerUpEvent] have taken place. It ensures that multiple passive gestures do not cause a stalemate that prevents the user from interacting with the app.

Recognizers that wish to delay resolving an arena past [PointerUpEvent] should call [hold] to delay sweep until [release] is called.

See also:

- [hold]
- [release]

