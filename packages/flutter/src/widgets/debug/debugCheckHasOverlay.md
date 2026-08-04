---
title: debugCheckHasOverlay
slug: debugCheckHasOverlay-function
---

```dart
bool debugCheckHasOverlay(BuildContext context)
```

Asserts that the given context has an [Overlay] ancestor.

To call this function, use the following pattern, typically in the relevant Widget's build method:

```dart
assert(debugCheckHasOverlay(context));
```

Always place this before any early returns, so that the invariant is checked in all cases. This prevents bugs from hiding until a particular codepath is hit.

This method can be expensive (it walks the element tree).

Does nothing if asserts are disabled. Always returns true.

