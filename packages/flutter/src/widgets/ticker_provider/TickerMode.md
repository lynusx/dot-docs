---
title: TickerMode
slug: TickerMode-class
---

在组件子树中启用或禁用 ticker（进而影响动画控制器）。

这只在 [AnimationController] 对象是通过具备组件感知能力的 ticker 提供者创建时才有效，例如使用 [TickerProviderStateMixin] 或 [SingleTickerProviderStateMixin]。

## 构造函数

### new

```dart
const TickerMode({
  Key? key,
  required bool enabled,
  required Widget child,
  bool forceFrames = false,
})
```

创建一个用于启用或禁用 ticker，并可选择强制生成帧的组件。

## 静态方法

### getNotifier

```dart
ValueListenable<bool> getNotifier(BuildContext context)
```

从 `context` 周围的 [TickerMode] 获取一个 [ValueListenable]，该对象指示给定子树中的 ticker 是否已启用。

当该 [TickerMode] 启用或禁用 ticker 时，此可监听对象会通知它的监听者。

虽然这个 [ValueListenable] 在周围 [TickerMode] 的生命周期内是稳定的，但调用此方法并不会在 `context` 与 [TickerMode] 之间建立依赖关系，因此当 ticker mode 在 true 和 false 之间变化时，拥有该 `context` 的组件不会重建。当 ticker mode 不影响当前屏幕上渲染的内容时（例如它只是用来使某个 [Ticker] 静音或取消静音），这种方式更为合适。由于没有建立依赖关系，当拥有该 `context` 的组件被移动到树中的新位置、可能拥有不同的 [TickerMode] 祖先时，它也不会被通知。发生这种情况时，该组件必须手动取消订阅旧的可监听对象，通过再次调用此方法从新的祖先 [TickerMode] 获取一个新对象，并重新订阅它。例如，[StatefulWidget] 可以在 [State.activate] 中执行此操作，该方法会在组件被移动到新位置后调用。

另外，也可以使用 [of] 代替此方法，在提供的 `context` 与祖先 [TickerMode] 之间建立依赖关系。在这种情况下，当 ticker mode 发生变化或组件被移动到新的 [TickerMode] 祖先下时，组件会自动重建，这简化了组件中的管理成本，代价是可能产生一些不必要的重建。

如果不存在 [TickerMode] 组件，此函数会返回一个 [ValueListenable]，其 [ValueListenable.value] 始终为 true。

### getValuesNotifier

```dart
ValueListenable<TickerModeData> getValuesNotifier(
  BuildContext context,
)
```

从 `context` 周围的 [TickerMode] 获取一个 [ValueListenable]，该对象指示给定子树中的 ticker 是否已启用。

当该 [TickerMode] 启用或禁用 ticker 时，此可监听对象会通知它的监听者。

虽然这个 [ValueListenable] 在周围 [TickerMode] 的生命周期内是稳定的，但调用此方法并不会在 `context` 与 [TickerMode] 之间建立依赖关系，因此当 ticker mode 数据发生变化时，拥有该 `context` 的组件不会重建。当 ticker mode 不影响当前屏幕上渲染的内容时（例如它只是用来使某个 [Ticker] 静音或取消静音），这种方式更为合适。由于没有建立依赖关系，当拥有该 `context` 的组件被移动到树中的新位置、可能拥有不同的 [TickerMode] 祖先时，它也不会被通知。发生这种情况时，该组件必须手动取消订阅旧的可监听对象，通过再次调用此方法从新的祖先 [TickerMode] 获取一个新对象，并重新订阅它。例如，[StatefulWidget] 可以在 [State.activate] 中执行此操作，该方法会在组件被移动到新位置后调用。

另外，也可以使用 [of] 代替此方法，在提供的 `context` 与祖先 [TickerMode] 之间建立依赖关系。在这种情况下，当 ticker mode 发生变化或组件被移动到新的 [TickerMode] 祖先下时，组件会自动重建，这简化了组件中的管理成本，代价是可能产生一些不必要的重建。

如果不存在 [TickerMode] 组件，此函数会返回一个 [ValueListenable]，其 [ValueListenable.value] 为 [TickerModeData.fallback]。

### merge

```dart
Widget merge({
  Key? key,
  bool? enabled,
  bool? forceFrames,
  required Widget child,
})
```

创建一个覆盖环境 ticker mode 值的 [TickerMode]。

给定的 `enabled` 和 `forceFrames` 在非 null 时会覆盖环境值；否则保留环境值。

### of

```dart
bool of(BuildContext context)
```

给定子树中的 ticker 应当启用还是禁用。

[TickerProviderStateMixin] 和 [SingleTickerProviderStateMixin] 会自动使用此方法来决定它们的 ticker 应当启用还是禁用。

如果不存在 [TickerMode] 组件，此函数默认返回 true。

典型用法如下：

```dart
// ignore: deprecated_member_use
bool tickingEnabled = TickerMode.of(context);
```

### valuesOf

```dart
TickerModeData valuesOf(BuildContext context)
```

返回该子树所请求的 ticker mode 值，并（如果存在祖先 [TickerMode]）与其建立依赖关系。

[TickerProviderStateMixin] 和 [SingleTickerProviderStateMixin] 会自动使用此方法来决定它们的 ticker 应当启用还是禁用。

如果不存在 [TickerMode] 组件，此值默认为启用 ticker 且不强制生成帧。

典型用法如下：

```dart
bool tickingEnabled = TickerMode.valuesOf(context).enabled;
```

## 实例属性

### child

树中位于该组件之下的组件。

{@macro flutter.widgets.ProxyWidget.child}

### enabled

该子树所请求的 ticker mode。

如果存在某个祖先 [TickerMode] 将此字段设为 false，则该子树实际生效的 ticker mode 可能与此值不同。

如果为 true，且所有祖先 [TickerMode] 也都启用，则该子树中的 ticker 会计时。

如果为 false，则无论任何祖先 [TickerMode] 如何设置，该子树中的 ticker 都不会计时。由此类 ticker 驱动的动画不会被暂停，它们只是不再调用各自的回调；时间仍会继续流逝。

### forceFrames

如果为 true，即使通常不会安排生成帧（例如设备屏幕已关闭），该子树中的 ticker 也会强制生成帧。

应谨慎使用此选项，因为它会在设备本应处于空闲状态时显著增加电量消耗。
