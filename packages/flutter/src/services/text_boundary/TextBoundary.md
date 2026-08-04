---
title: TextBoundary
slug: TextBoundary-class
---

An interface for retrieving the logical text boundary (as opposed to the visual boundary) at a given code unit offset in a document.

Either the [getTextBoundaryAt] method, or both the [getLeadingTextBoundaryAt] method and the [getTrailingTextBoundaryAt] method must be implemented.

## 构造函数

### new

```dart
const TextBoundary()
```

A constant constructor to enable subclass override.

## 实例方法

### getLeadingTextBoundaryAt

```dart
int? getLeadingTextBoundaryAt(int position)
```

Returns the offset of the closest text boundary before or at the given `position`, or null if no boundaries can be found.

The return value, if not null, is usually less than or equal to `position`.

The range of the return value is given by the closed interval `[0, string.length]`.

### getTextBoundaryAt

```dart
TextRange getTextBoundaryAt(int position)
```

Returns the text boundary range that encloses the input position.

The returned [TextRange] may contain `-1`, which indicates no boundaries can be found in that direction.

### getTrailingTextBoundaryAt

```dart
int? getTrailingTextBoundaryAt(int position)
```

Returns the offset of the closest text boundary after the given `position`, or null if there is no boundary can be found after `position`.

The return value, if not null, is usually greater than `position`.

The range of the return value is given by the closed interval `[0, string.length]`.

