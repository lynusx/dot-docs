---
title: OverlayRoute
slug: OverlayRoute-class
---

一个在 [Navigator] 的 [Overlay] 中显示 widget 的路由。

另请参阅：

- [Route],其中记录了 `T` 泛型类型参数的含义。

## 构造函数

### new

```dart
OverlayRoute({RouteSettings? settings, bool? requestFocus})
```

创建一个知道如何与 [Overlay] 交互的路由。

## 实例属性

### finishedWhenPopped

无 setter
控制 [didPop] 是否调用 [NavigatorState.finalizeRoute]。

如果为 true,该路由会在 [didPop] 期间移除其覆盖层条目（overlay entries）。子类如果希望延迟这一销毁过程（例如在从覆盖层中移除之前先为路由的退场播放动画）,可以重写该 getter。

从 [finishedWhenPopped] 返回 false 的子类,需要自行负责调用 [NavigatorState.finalizeRoute]。

## 实例方法

### createOverlayEntries

```dart
Iterable<OverlayEntry> createOverlayEntries()
```

子类应重写该 getter,以返回用于该覆盖层的构建器。
