---
title: CachingIterable
slug: CachingIterable-class
---

A lazy caching version of [Iterable].

This iterable is efficient in the following ways:

- It will not walk the given iterator more than you ask for.

- If you use it twice (e.g. you check [isNotEmpty], then use [single]), it will only walk the given iterator once. This caching will even work efficiently if you are running two side-by-side iterators on the same iterable.

- [toList] uses its EfficientLength variant to create its list quickly.

It is inefficient in the following ways:

- The first iteration through has caching overhead.

- It requires more memory than a non-caching iterator.

- The [length] and [toList] properties immediately pre-cache the entire list. Using these fields therefore loses the laziness of the iterable. However, it still gets cached.

The caching behavior is propagated to the iterators that are created by [map], [where], [expand], [take], [takeWhile], [skip], and [skipWhile], and is used by the built-in methods that use an iterator like [isNotEmpty] and [single].

Because a CachingIterable only walks the underlying data once, it cannot be used multiple times with the underlying data changing between each use. You must create a new iterable each time. This also applies to any iterables derived from this one, e.g. as returned by `where`.

## 构造函数

### new

```dart
CachingIterable(Iterator<E> _prefillIterator)
```

Creates a [CachingIterable] using the given [Iterator] as the source of data.

The iterator must not throw exceptions.

Since the argument is an [Iterator], not an [Iterable], it is guaranteed that the underlying data set will only be walked once. If you have an [Iterable], you can pass its [iterator] field as the argument to this constructor.

You can this with an existing `sync*` function as follows:

```dart
Iterable<int> range(int start, int end) sync* {
  for (int index = start; index <= end; index += 1) {
    yield index;
  }
}

Iterable<int> i = CachingIterable<int>(range(1, 5).iterator);
print(i.length); // walks the list
print(i.length); // efficient
```

Beware that this will eagerly evaluate the `range` iterable, and because of that it would be better to just implement `range` as something that returns a `List` to begin with if possible.

