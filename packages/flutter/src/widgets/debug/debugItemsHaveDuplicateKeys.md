---
title: debugItemsHaveDuplicateKeys
slug: debugItemsHaveDuplicateKeys-function
---

```dart
bool debugItemsHaveDuplicateKeys(Iterable<Widget> items)
```

Asserts if the given list of items contains any duplicate non-null keys.

To invoke this function, use the following pattern:

```dart
assert(!debugItemsHaveDuplicateKeys(items));
```

For a version of this function specifically intended for parents checking their children lists, see [debugChildrenHaveDuplicateKeys].

Does nothing if asserts are disabled. Always returns false.

