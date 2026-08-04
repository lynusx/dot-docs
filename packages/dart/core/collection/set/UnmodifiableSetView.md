---
title: UnmodifiableSetView
slug: UnmodifiableSetView-class
---

An unmodifiable [Set] view of another [Set].

Methods that could change the set, such as [add] and [remove], must not be called.

```dart
final baseSet = <String>{'Mars', 'Mercury', 'Earth', 'Venus'};
final unmodifiableSetView = UnmodifiableSetView(baseSet);

// Remove an element from the original set.
baseSet.remove('Venus');
print(unmodifiableSetView); // {Mars, Mercury, Earth}

unmodifiableSetView.remove('Earth'); // Throws.
```

## 构造函数

### new

```dart
UnmodifiableSetView(Set<E> source)
```

Creates an [UnmodifiableSetView] of [source].

