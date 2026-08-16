---
title: TickerModeData
slug: TickerModeData-class
---

描述某个子树实际生效的 ticker 行为的不可变复合值。

此类的实例由 [TickerMode.valuesOf] 和 [TickerMode.getValuesNotifier] 生成，反映了在考虑所有祖先 [TickerMode] 组件之后，组件树中某个位置实际适用的值。

各字段的语义：

- [enabled]：只有当所有祖先 [TickerMode.enabled] 值与本地 [TickerMode.enabled] 都为 true（逻辑与）时，ticker 才被视为已启用。为 false 时，ticker 处于静音状态（时间仍会流逝，但不会调用回调）。
- [forceFrames]：为 true 时，子树中的 ticker 在活动期间会使用 [SchedulerBinding.scheduleForcedFrame] 请求生成帧。此值在各祖先之间按逻辑或组合，因此只要有任意祖先请求强制生成帧，该子树就会启用此行为。

对大多数组件而言，无需读取这些值；[SingleTickerProviderStateMixin] 和 [TickerProviderStateMixin] 等 mixin 会自动将它们应用到自己提供的 [Ticker] 上。只有需要显式观察或响应 ticker 策略时，才需要使用此类。

## 构造函数

### new

```dart
const TickerModeData({required bool enabled, required bool forceFrames})
```

创建一个 [TickerModeData]。

## 静态属性

### fallback

不存在祖先 [TickerMode] 时使用的回退值。

对应 ticker 处于启用状态且不强制生成帧。

## 实例属性

### enabled

该子树的 ticker 是否已启用（未被静音）。

实际生效值为所有祖先与本地 [TickerMode.enabled] 值的逻辑与。

### forceFrames

ticker 在活动期间是否应请求强制生成帧。

实际生效值为所有祖先与本地 [TickerMode.forceFrames] 值的逻辑或。强制生成帧可能增加电量消耗，应谨慎使用。
