---
title: ImageCache
slug: ImageCache-class
---

用于缓存图片的类。

实现了一个最近最少使用（LRU）缓存，最多可缓存 1000 张图片，总大小不超过 100 MB。可以使用 [maximumSize] 和 [maximumSizeBytes] 调整这两个上限。

该缓存还保存着一份"活跃"引用列表。如果一个图片的 [ImageStreamCompleter] 在添加至少一个监听器之后，其监听器数量从未降为零，则该图片被视为活跃状态。缓存使用 [ImageStreamCompleter.addOnLastListenerRemovedCallback] 来判断这种情况何时发生。

[putIfAbsent] 方法是此缓存 API 的主要入口。它会返回给定键对应的已缓存 [ImageStreamCompleter]（如果存在）；如果不存在，则调用给定的回调函数先获取它。无论哪种情况，该键都会被移动到"最近使用"位置。

调用者可以通过 [containsKey] 判断某张图片是否已在缓存中——如果该图片正被缓存以待定或已完成状态追踪，则返回 true。使用 [statusForKey] 方法可以获得更细粒度的信息。

通常不会直接使用此类。[ImageProvider] 类及其子类会自动处理图片的缓存。

[PaintingBinding] 持有此缓存的一个共享实例，可以通过 [painting] 库中的顶层属性 [imageCache] 获取。

{@tool snippet}

此示例展示如何提供自定义的缓存逻辑，并替换全局的 [imageCache] 变量。

```dart
/// 这是 [ImageCache] 的自定义实现，可以在其中重写相关逻辑。
class MyImageCache extends ImageCache {
  @override
  void clear() {
    print('Clearing cache!');
    super.clear();
  }
}

class MyWidgetsBinding extends WidgetsFlutterBinding {
  @override
  ImageCache createImageCache() => MyImageCache();
}

void main() {
  // 该构造函数会设置全局变量。
  MyWidgetsBinding();
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return Container();
  }
}
```

{@end-tool}

## 实例属性

### currentSize

no setter
当前已缓存条目的数量。

### currentSizeBytes

no setter
当前已缓存条目的大小（以字节为单位）。

### liveImageCount

no setter
[ImageCache] 持有的活跃图片数量。

可与用于 keepAlive 图片的 [ImageCache.currentSize] 进行对比。

### maximumSize

no setter
缓存中可存储的最大条目数量。

一旦缓存条目达到此数量，添加新条目时会淘汰最近最少使用的条目。

### maximumSize

更改缓存的最大条目数量。

如果新的大小小于当前元素数量，多余的元素会被立即淘汰。因此，将此值设为零后再恢复为原值，可以立即清空缓存。

### maximumSizeBytes

no setter
缓存中可存储条目的最大大小（以字节为单位）。

一旦已缓存的字节数超过此值，就会淘汰最近最少使用的条目，直到字节数低于该上限。

### maximumSizeBytes

更改缓存的最大字节数。

如果新的大小小于当前的字节大小，多余的元素会被立即淘汰。因此，将此值设为零后再恢复为原值，可以立即清空缓存。

### pendingImageCount

no setter
[ImageCache] 中被追踪为待定状态的图片数量。

可与用于 keepAlive 图片的 [ImageCache.currentSize] 进行对比。

## 实例方法

### clear

```dart
void clear()
```

从缓存中淘汰所有待定条目和 keepAlive 条目。

例如，当根资源包（asset bundle）已更新、因此必须获取新图片时，此方法会很有用。

尚未完成加载的图片不会从缓存中移除，待其加载完成后会正常插入缓存。

此方法不会清除对图片的活跃引用，因为清除这些引用并不能减轻内存压力——这些图片在应用代码中仍有监听器，仍会驻留在内存中。

要清除活跃引用，请使用 [clearLiveImages]。

### clearLiveImages

```dart
void clearLiveImages()
```

清除此缓存中所有对图片的活跃引用。

如果一个图片的 [ImageStreamCompleter] 在添加至少一个监听器之后，其监听器数量从未降为零，则该图片被视为活跃状态。判断这种情况何时发生使用的是 [ImageStreamCompleter.addOnLastListenerRemovedCallback]。

热重载后会调用此方法，以淘汰已发生变化的资源所对应的过期图片数据引用。调用此方法并不能减轻内存压力，因为活跃图片缓存只追踪那些同时还被至少一个其他对象持有的图片实例。

### containsKey

```dart
bool containsKey(Object key)
```

返回此 `key` 之前是否已通过 [putIfAbsent] 添加过。

### evict

```dart
bool evict(Object key, {bool includeLive = true})
```

从缓存中淘汰单个条目，如果成功则返回 true。

等待完成的待定图片也会一并移除，如果成功则返回 true。当一个待定图片被移除时，其监听器也会一并移除，以防止它在最终完成时又将自己重新添加到缓存中。

如果此方法移除了一个待定图片，它还会一并移除该图片对应的活跃追踪状态，因为此时已无法确定该图片是否还会完成加载或是否还会有任何监听器，若不移除活跃引用，可能会导致缓存进入一种状态：后续所有对 [putIfAbsent] 的调用都会返回一个永远不会完成的 [ImageStreamCompleter]。

如果此方法移除的是一个已完成的图片，它*不会*移除对该图片的活跃引用，该引用只有在完成器（completer）的监听器数量降为零时才会被清除。要清除活跃图片引用（无论图片是否已完成），请使用 [clearLiveImages]。

`key` 必须与 [ImageCache.putIfAbsent] 中用于缓存图片的对象相等。

如果键不是立即可得的（这种情况很常见），可以考虑改用 [ImageProvider.evict] 间接调用此方法。

`includeLive` 参数决定是否也淘汰那些在组件树中仍有监听器的图片。当图片可能已损坏、需要被缓存完全丢弃时，应将此参数设为 true。当调用 evict 是为了减轻内存压力时，应将此参数设为 false，因为仍有监听器的图片实际上不会真正从内存中淘汰，后续再次加载它时反而会为该图片重新分配更多内存。

另请参阅：

- [ImageProvider]，用于向 [Image] 组件提供图片。

### putIfAbsent

```dart
ImageStreamCompleter? putIfAbsent(
  Object key,
  ImageStreamCompleter Function() loader, {
  ImageErrorListener? onError,
})
```

返回给定键对应的已缓存 [ImageStream]（如果存在）；如果不存在，则调用给定的回调函数先获取它。无论哪种情况，该键都会被移动到"最近使用"位置。

如果加载器（loader）抛出异常，只有在同时提供了 `onError` 时才会捕获该异常。当解析图片时捕获到异常时，不会缓存任何完成器（completer），并返回 `null` 而非新的完成器。

大于 [maximumSizeBytes] 的图片不会被缓存，也不会导致缓存中的其他图片被淘汰。

### statusForKey

```dart
ImageCacheStatus statusForKey(Object key)
```

给定 `key` 对应的 [ImageCacheStatus] 信息。
