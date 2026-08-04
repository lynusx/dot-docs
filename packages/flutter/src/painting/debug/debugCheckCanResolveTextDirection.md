---
title: debugCheckCanResolveTextDirection
slug: debugCheckCanResolveTextDirection-function
---

```dart
bool debugCheckCanResolveTextDirection(
  TextDirection? direction,
  String target,
)
```

Asserts that a given [TextDirection] is not null.

Used by painting library classes that require a [TextDirection] to resolve their properties, such as [BorderRadiusDirectional].

Does nothing if asserts are disabled. Always returns true.

See also:

- [debugCheckHasDirectionality], which is a similar widgets-library level function.

