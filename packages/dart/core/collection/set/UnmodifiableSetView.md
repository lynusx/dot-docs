---
title: UnmodifiableSetView
slug: UnmodifiableSetView-class
---

另一个 [Set] 的不可修改的 [Set] 视图。

不得调用可能改变该集合的方法，例如 [add] 和 [remove]。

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

创建 [source] 的一个 [UnmodifiableSetView]。
