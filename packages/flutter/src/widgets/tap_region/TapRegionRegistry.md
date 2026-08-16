---
title: TapRegionRegistry
slug: TapRegionRegistry-class
---

一个用于向 [RenderTapRegionSurface]（通常通过 [TapRegionSurface] 组件创建）注册或取消注册 [RenderTapRegion]（通常通过 [TapRegion] 组件创建）的接口。

## 静态方法

### maybeOf

```dart
TapRegionRegistry? maybeOf(BuildContext context)
```

用于查找距其最近的 [TapRegionRegistry]，例如 [RenderTapRegionSurface]。

### of

```dart
TapRegionRegistry of(BuildContext context)
```

用于查找距其最近的 [TapRegionRegistry]，例如 [RenderTapRegionSurface]。

如果找不到 [TapRegionRegistry]，会抛出异常。

## 实例方法

### registerTapRegion

```dart
void registerTapRegion(RenderTapRegion region)
```

向该注册表注册给定的 [RenderTapRegion]。

### unregisterTapRegion

```dart
void unregisterTapRegion(RenderTapRegion region)
```

从该注册表取消注册给定的 [RenderTapRegion]。
