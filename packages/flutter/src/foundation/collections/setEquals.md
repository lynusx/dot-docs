---
title: setEquals
slug: setEquals-function
---

```dart
bool setEquals(Set<T>? a, Set<T>? b)
```

Compares two sets for element-by-element equality.

Returns true if the sets are both null, or if they are both non-null, have the same length, and contain the same members. Returns false otherwise. Order is not compared.

If the elements are maps, lists, sets, or other collections/composite objects, then the contents of those elements are not compared element by element unless their equality operators ([Object.==]) do so. For checking deep equality, consider using the [DeepCollectionEquality] class.

See also:

- [listEquals], which does something similar for lists.
- [mapEquals], which does something similar for maps.

