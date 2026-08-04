---
title: debugCheckHasMaterial
slug: debugCheckHasMaterial-function
---

```dart
bool debugCheckHasMaterial(BuildContext context)
```

Asserts that the given context has a [Material] ancestor within the closest [LookupBoundary].

Used by many Material Design widgets to make sure that they are only used in contexts where they can print ink onto some material.

To call this function, use the following pattern, typically in the relevant Widget's build method:

```dart
assert(debugCheckHasMaterial(context));
```

Always place this before any early returns, so that the invariant is checked in all cases. This prevents bugs from hiding until a particular codepath is hit.

This method can be expensive (it walks the element tree).

Does nothing if asserts are disabled. Always returns true.

