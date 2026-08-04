---
title: InspectorSelection
slug: InspectorSelection-class
---

Mutable selection state of the inspector.

## 构造函数

### new

```dart
InspectorSelection()
```

Creates an instance of [InspectorSelection].

## 实例属性

### active
no setter
Whether the selected render object is attached to the tree or has gone out of scope.

### candidates
no setter
Render objects that are candidates to be selected.

Tools may wish to iterate through the list of candidates.

### current
no setter
Selected render object typically from the [candidates] list.

Setting [candidates] or calling [clear] resets the selection.

Returns null if the selection is invalid.

### currentElement
no setter
Selected [Element] consistent with the [current] selected [RenderObject].

Setting [candidates] or calling [clear] resets the selection.

Returns null if the selection is invalid.

### index
no setter
Index within the list of candidates that is currently selected.

## 实例方法

### clear

```dart
void clear()
```

Set the selection to empty.

### clearCandidates

```dart
void clearCandidates()
```

Clears [candidates] without changing [current] or [currentElement].

Used when the selection is updated from DevTools or another tool so stale on-device hit-test candidates are not drawn on the overlay.

