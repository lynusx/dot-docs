---
title: UnmodifiableListView
slug: UnmodifiableListView-class
---

另一个 List 的不可修改的 [List] 视图。

元素的来源可以是 [List]，也可以是任何具有高效 [Iterable.length] 和 [Iterable.elementAt] 实现的 [Iterable]。

```dart
final numbers = <int>[10, 20, 30];
final unmodifiableListView = UnmodifiableListView(numbers);

// Insert new elements into the original list.
numbers.addAll([40, 50]);
print(unmodifiableListView); // [10, 20, 30, 40, 50]

unmodifiableListView.remove(20); // Throws.
```

## 构造函数

### new

```dart
UnmodifiableListView(Iterable<E> source)
```

创建一个以 [source] 为后备存储的不可修改列表。

元素的 [source] 可以是 [List]，也可以是任何具有高效 [Iterable.length] 和 [Iterable.elementAt] 实现的 [Iterable]。
