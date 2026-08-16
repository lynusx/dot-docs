---
title: TapRegion
slug: TapRegion-class
---

一个组件，用于定义一个可以检测其自身内部或外部，以及其所属分组内任意区域点按情况的区域，且不参与[手势消歧](https://flutter.dev/to/gesture-disambiguation)系统（除非 [consumeOutsideTaps] 为 true，此时会消耗点按按下事件）。

该组件会向距其最近的祖先 [TapRegionSurface] 表明，其子组件所占据的区域将参与该 surface 的点按检测。

如果该区域属于某个分组（通过其 [groupId] 确定），则该分组中的所有区域会作为一个整体运作。

如果不存在 [TapRegionSurface] 祖先，则 [TapRegion] 不会执行任何操作。

[TapRegion] 能够感知 [Navigator] 中的 [Route]，因此在用户导航到另一个页面之后，不会再调用 [onTapOutside] 或 [onTapUpOutside]。

{@tool dartpad}
本示例展示了一个 [TapRegion]，当检测到在其轮廓区域内部或外部发生点按时，会更新状态消息。

** See code in examples/api/lib/widgets/tap_region/tap_region.0.dart **
{@end-tool}

{@tool dartpad}
本示例展示了两个共享同一个 [groupId] 的 [TapRegion]。由于分组内的区域被视为一个整体，点按其中任意一个框的内部都会触发两者的 [onTapInside]，点按外部都会触发两者的 [onTapOutside]。

** See code in examples/api/lib/widgets/tap_region/tap_region.1.dart **
{@end-tool}

## 构造函数

### new

```dart
const TapRegion({
  Key? key,
  required Widget? child,
  bool enabled = true,
  HitTestBehavior behavior = HitTestBehavior.deferToChild,
  TapRegionCallback? onTapOutside,
  TapRegionCallback? onTapInside,
  TapRegionUpCallback? onTapUpOutside,
  TapRegionUpCallback? onTapUpInside,
  Object? groupId,
  bool consumeOutsideTaps = false,
  String? debugLabel,
})
```

创建一个 const 的 [TapRegion]。

[child] 参数是必需的。

## 实例属性

### behavior

在命中测试期间，决定命中测试如何向子组件传播，以及是否考虑该 [TapRegion] 后方目标的行为方式。

默认值为 [HitTestBehavior.deferToChild]。

允许的取值及其含义参见 [HitTestBehavior]。

### consumeOutsideTaps

如果为 true，那么该区域所属的分组会阻止所有事件在手势竞技场（gesture arena）中继续传播。

如果你希望在调用 [onTapOutside] 时阻止事件传递给 [GestureDetector]，这个属性会很有用。

如果同一 [groupId] 下的其他 [TapRegion] 将 [consumeOutsideTaps] 设为 false，而这一个设为 true，那么这一个会优先生效，该事件会被消耗掉。

默认值为 false。

### debugLabel

一个可选的调试标签，用于在调试模式下辅助调试。

在发布模式下为 null。

### enabled

该 [TapRegion] 是否作为组合区域的一部分处于启用状态。

### groupId

一个可选的分组 ID，用于将多个 [TapRegion] 分为一组，使它们作为一个区域运作。如果某次点按命中了分组中的某个成员，那么该分组中所有成员的 [onTapOutside] / [onTapUpOutside] 都不会被调用。如果分组中的某个成员被命中，那么所有成员的 [onTapInside] / [onTapUpInside] 都会被调用。

如果分组 ID 为 null，则只对该区域自身进行命中测试。

### onTapInside

当检测到在该 [TapRegion] 内部（或任何与其具有相同 [groupId] 的其他点按区域内部，如果有的话）发生按下时调用的回调。

传给该函数的 [PointerDownEvent] 就是引发本次通知的事件。如果该区域属于某个分组（即设置了 [groupId]），那么该事件也有可能发生在该区域自身范围之外，但一定会在分组中某个成员的区域范围之内。

另请参阅：

- [onTapUpInside]，当检测到在该区域内部发生抬起时调用。

### onTapOutside

当检测到在该 [TapRegion] 及任何与其具有相同 [groupId] 的其他区域之外（如果有的话）发生按下时调用的回调。

传给该函数的 [PointerDownEvent] 就是引发本次通知的事件。如果该区域属于某个分组（即设置了 [groupId]），那么该事件也有可能发生在该区域自身范围之外，但一定会在分组中某个成员的区域范围之内。

另请参阅：

- [onTapUpOutside]，当检测到在该区域外部发生抬起时调用。

### onTapUpInside

当检测到在该 [TapRegion] 内部（或任何与其具有相同 [groupId] 的其他点按区域内部，如果有的话）发生抬起时调用的回调。

传给该函数的 [PointerUpEvent] 就是引发本次通知的事件。如果该区域属于某个分组（即设置了 [groupId]），那么该事件也有可能发生在该区域自身范围之外，但一定会在分组中某个成员的区域范围之内。

另请参阅：

- [onTapInside]，当检测到在该区域内部发生按下时调用。

### onTapUpOutside

当检测到在该 [TapRegion] 及任何与其具有相同 [groupId] 的其他区域之外（如果有的话）发生抬起时调用的回调。

传给该函数的 [PointerUpEvent] 就是引发本次通知的事件。如果该区域属于某个分组（即设置了 [groupId]），那么该事件也有可能发生在该区域自身范围之外，但一定会在分组中某个成员的区域范围之内。

另请参阅：

- [onTapOutside]，当检测到在该区域外部发生按下时调用。
