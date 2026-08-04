---
title: PageStorageBucket
slug: PageStorageBucket-class
---

A storage bucket associated with a page in an app.

Useful for storing per-page state that persists across navigations from one page to another.

## 实例方法

### readState

```dart
dynamic readState(BuildContext context, {Object? identifier})
```

Read given data from into this page storage bucket using the specified identifier or an identifier computed from the given context. The computed identifier is based on the [PageStorageKey]s found in the path from context to the [PageStorage] widget that owns this page storage bucket.

If an explicit identifier is not provided and no [PageStorageKey]s are found, then null is returned.

### writeState

```dart
void writeState(
  BuildContext context,
  dynamic data, {
  Object? identifier,
})
```

Write the given data into this page storage bucket using the specified identifier or an identifier computed from the given context. The computed identifier is based on the [PageStorageKey]s found in the path from context to the [PageStorage] widget that owns this page storage bucket.

If an explicit identifier is not provided and no [PageStorageKey]s are found, then the `data` is not saved.

