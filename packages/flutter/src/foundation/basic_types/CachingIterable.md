---
title: CachingIterable
slug: CachingIterable-class
---

[Iterable] 的一个惰性缓存版本。

此可迭代对象在以下方面是高效的：

- 它不会比你要求的次数遍历给定的迭代器更多次。

- 如果你使用它两次（例如先检查 [isNotEmpty]，再使用 [single]），它只会遍历给定的迭代器一次。即使你在同一个可迭代对象上并行运行两个迭代器，这种缓存也能高效工作。

- [toList] 使用其 EfficientLength 变体来快速创建列表。

此可迭代对象在以下方面是低效的：

- 第一次遍历会有缓存开销。

- 它比非缓存迭代器需要更多内存。

- [length] 和 [toList] 属性会立即预先缓存整个列表。因此使用这些字段会丧失该可迭代对象的惰性，不过其结果仍然会被缓存。

由 [map]、[where]、[expand]、[take]、[takeWhile]、[skip] 和 [skipWhile] 创建的迭代器都会继承这种缓存行为，像 [isNotEmpty] 和 [single] 这类使用迭代器的内置方法也会用到它。

由于 CachingIterable 只会遍历底层数据一次，因此在两次使用之间底层数据发生变化的情况下，不能重复使用同一个 CachingIterable。你必须每次都创建一个新的可迭代对象。这一点对由此对象派生出的任何可迭代对象（例如通过 `where` 返回的对象）同样适用。

## 构造函数

### new

```dart
CachingIterable(Iterator<E> _prefillIterator)
```

使用给定的 [Iterator] 作为数据源，创建一个 [CachingIterable]。

该迭代器不能抛出异常。

由于参数是一个 [Iterator] 而非 [Iterable]，因此可以保证底层数据集只会被遍历一次。如果你有一个 [Iterable]，可以将其 [iterator] 字段作为此构造函数的参数传入。

你可以像下面这样与一个既有的 `sync*` 函数配合使用：

```dart
Iterable<int> range(int start, int end) sync* {
  for (int index = start; index <= end; index += 1) {
    yield index;
  }
}

Iterable<int> i = CachingIterable<int>(range(1, 5).iterator);
print(i.length); // 遍历列表
print(i.length); // 高效
```

请注意，这会立即求值（eagerly evaluate）`range` 这个可迭代对象，因此如果可行的话，最好直接将 `range` 实现为返回一个 `List` 的形式。
