---
title: OverlayState
slug: OverlayState-class
---

The current state of an [Overlay].

Used to insert [OverlayEntry]s into the overlay using the [insert] and [insertAll] functions.

## 实例方法

### debugIsVisible

```dart
bool debugIsVisible(OverlayEntry entry)
```

(DEBUG ONLY) Check whether a given entry is visible (i.e., not behind an opaque entry).

This is an O(N) algorithm, and should not be necessary except for debug asserts. To avoid people depending on it, this function is implemented only in debug mode, and always returns false in release mode.

### insert

```dart
void insert(
  OverlayEntry entry, {
  OverlayEntry? below,
  OverlayEntry? above,
})
```

Insert the given entry into the overlay.

If `below` is non-null, the entry is inserted just below `below`. If `above` is non-null, the entry is inserted just above `above`. Otherwise, the entry is inserted on top.

It is an error to specify both `above` and `below`.

### insertAll

```dart
void insertAll(
  Iterable<OverlayEntry> entries, {
  OverlayEntry? below,
  OverlayEntry? above,
})
```

Insert all the entries in the given iterable.

If `below` is non-null, the entries are inserted just below `below`. If `above` is non-null, the entries are inserted just above `above`. Otherwise, the entries are inserted on top.

It is an error to specify both `above` and `below`.

### rearrange

```dart
void rearrange(
  Iterable<OverlayEntry> newEntries, {
  OverlayEntry? below,
  OverlayEntry? above,
})
```

Remove all the entries listed in the given iterable, then reinsert them into the overlay in the given order.

Entries mention in `newEntries` but absent from the overlay are inserted as if with [insertAll].

Entries not mentioned in `newEntries` but present in the overlay are positioned as a group in the resulting list relative to the entries that were moved, as specified by one of `below` or `above`, which, if specified, must be one of the entries in `newEntries`:

If `below` is non-null, the group is positioned just below `below`. If `above` is non-null, the group is positioned just above `above`. Otherwise, the group is left on top, with all the rearranged entries below.

It is an error to specify both `above` and `below`.

