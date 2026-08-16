---
title: BoxPainter
slug: BoxPainter-class
---

一个有状态的类，用于绘制特定的 [Decoration]。

[BoxPainter] 对象可以缓存资源，以便多次使用。

[BoxPainter] 使用的部分资源可能是异步加载的。此时会触发 [onChanged] 回调。若要在绘制器被丢弃后停止触发此回调，请调用 [dispose]。

## 构造函数

### new

```dart
const BoxPainter([VoidCallback? onChanged])
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可在 const 表达式中使用。

## 实例属性

### onChanged

当装饰所使用的某个异步加载资源（例如图像）加载完成时触发的回调。触发此回调时，应再次调用 [paint] 方法。

资源可能要到 [paint] 被调用之后才开始加载，因为它们可能依赖于具体配置。

## 实例方法

### dispose

```dart
void dispose()
```

丢弃此对象持有的所有资源。

调用此方法后，[onChanged] 回调将不再被触发。

### paint

```dart
void paint(
  Canvas canvas,
  Offset offset,
  ImageConfiguration configuration,
)
```

使用给定的配置，在给定的画布上绘制创建此对象时所对应的 [Decoration]。

作为第三个参数传入的 [ImageConfiguration] 对象，至少必须包含一个非 null 的 [Size]。

若此对象为绘制缓存了资源（例如 [Paint] 对象），则以新配置调用 [paint] 时可能会清空该缓存。因此，对于某一帧中要绘制的每个不同矩形，分别调用 [Decoration.createBoxPainter] 可能效率更高。

例如，若某个装饰的持有者想将同一个装饰绘制两次——一次绘制其整体大小，一次只绘制右下角部分——它可能会为此各获取一个 [BoxPainter] 实例。但当其尺寸变化时，它仍可以继续使用这些相同的实例，因为之前的资源已不再相关，丢弃它们也不会造成问题。

实现时应在画布上的一个矩形区域内绘制装饰，该矩形的左上角位于给定的 `offset`，大小由 `configuration.size` 给出。

当 [Decoration] 在 [Container] 或 [DecoratedBox]（[Container] 内部使用的正是它）中绘制时，[ImageConfiguration.textDirection] 属性会根据环境中的 [Directionality] 自动填充。
