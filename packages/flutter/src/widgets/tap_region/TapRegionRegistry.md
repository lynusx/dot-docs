---
title: TapRegionRegistry
slug: TapRegionRegistry-class
---

An interface for registering and unregistering a [RenderTapRegion] (typically created with a [TapRegion] widget) with a [RenderTapRegionSurface] (typically created with a [TapRegionSurface] widget).

## 静态方法

### maybeOf

```dart
TapRegionRegistry? maybeOf(BuildContext context)
```

Allows finding of the nearest [TapRegionRegistry], such as a [RenderTapRegionSurface].

### of

```dart
TapRegionRegistry of(BuildContext context)
```

Allows finding of the nearest [TapRegionRegistry], such as a [RenderTapRegionSurface].

Will throw if a [TapRegionRegistry] isn't found.

## 实例方法

### registerTapRegion

```dart
void registerTapRegion(RenderTapRegion region)
```

Register the given [RenderTapRegion] with the registry.

### unregisterTapRegion

```dart
void unregisterTapRegion(RenderTapRegion region)
```

Unregister the given [RenderTapRegion] with the registry.

