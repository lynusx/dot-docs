---
title: debugCheckHasTable
slug: debugCheckHasTable-function
---

```dart
bool debugCheckHasTable(BuildContext context)
```

Asserts that the given context has a [Table] ancestor.

Used by [TableRowInkWell] to make sure that it is only used in an appropriate context.

To invoke this function, use the following pattern, typically in the relevant Widget's build method:

```dart
assert(debugCheckHasTable(context));
```

Always place this before any early returns, so that the invariant is checked in all cases. This prevents bugs from hiding until a particular codepath is hit.

This method can be expensive (it walks the element tree).

Does nothing if asserts are disabled. Always returns true.

