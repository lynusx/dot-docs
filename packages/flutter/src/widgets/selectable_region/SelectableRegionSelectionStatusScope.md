---
title: SelectableRegionSelectionStatusScope
slug: SelectableRegionSelectionStatusScope-class
---

Notifies its listeners when the selection under a [SelectableRegion] or [SelectionArea] is being changed or finalized.

Use [SelectableRegionSelectionStatusScope.maybeOf], to access the [ValueListenable] of type [SelectableRegionSelectionStatus] under a [SelectableRegion]. Its listeners will be called even when the value of the [SelectableRegionSelectionStatus] does not change.

## 静态方法

### maybeOf

```dart
ValueListenable<SelectableRegionSelectionStatus>? maybeOf(
  BuildContext context,
)
```

The closest instance of this class that encloses the given context.

If there is no enclosing [SelectableRegion] or [SelectionArea] widget, then null is returned.

Calling this method will create a dependency on the closest [SelectableRegionSelectionStatusScope] in the [context], if there is one.

## 实例属性

### selectionStatusNotifier
Tracks updates to the [SelectableRegionSelectionStatus] of the owning [SelectableRegion].

Listeners will be called even when the value of the [SelectableRegionSelectionStatus] does not change. The selection under the [SelectableRegion] still may have changed.

