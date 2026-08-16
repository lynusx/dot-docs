---
title: RenderTapRegion
slug: RenderTapRegion-class
---

一个渲染对象，用于定义一个可以检测其自身内部或外部，以及其所属分组内任意区域点按情况的区域，且不参与[手势消歧](https://flutter.dev/to/gesture-disambiguation)系统。

该渲染对象会向距其最近的祖先 [TapRegionSurface] 表明，其子组件所占据的区域（如果 [behavior] 为 [HitTestBehavior.opaque]，则为其自身所占据的区域）将参与该 surface 的点按检测。

如果该区域属于某个分组（通过其 [groupId] 确定），则该分组中的所有区域会作为一个整体运作。

如果渲染树中不存在 [RenderTapRegionSurface] 祖先，则 [RenderTapRegion] 不会执行任何操作。

[behavior] 属性描述了在命中测试期间，决定命中测试如何向子组件传播，以及是否考虑点按区域后方目标的行为方式。默认值为 [HitTestBehavior.deferToChild]。允许的取值及其含义参见 [HitTestBehavior]。

另请参阅：

- [TapRegion]，一个会将 [RenderTapRegion] 插入渲染树的组件。

## 构造函数

### new

```dart
RenderTapRegion({
  TapRegionRegistry? registry,
  bool enabled = true,
  bool consumeOutsideTaps = false,
  TapRegionCallback? onTapOutside,
  TapRegionCallback? onTapInside,
  TapRegionUpCallback? onTapUpOutside,
  TapRegionUpCallback? onTapUpInside,
  HitTestBehavior behavior = HitTestBehavior.deferToChild,
  Object? groupId,
  String? debugLabel,
})
```

创建一个 [RenderTapRegion]。

## 实例属性

### consumeOutsideTaps

无 setter
触发调用 [onTapOutside] 或 [onTapUpOutside] 的点按事件，是否会继续参与手势竞技场（gesture arena）。

如果同一分组中的任意 [RenderTapRegion] 将 [consumeOutsideTaps] 设为 true，那么该点按事件会在其他手势识别器处理之前被消耗掉。

### debugLabel

调试构建中使用的标签。在发布构建中为 null。

### enabled

无 setter
该区域是否应当参与组合区域。

### groupId

无 setter
一个可选的分组 ID，用于将多个 [RenderTapRegion] 分为一组，使它们作为一个区域运作。如果某次点按命中了分组中的某个成员，那么该分组中所有成员的 [onTapOutside] / [onTapUpOutside] 都不会被调用。如果分组中的某个成员被命中，那么所有成员的 [onTapInside] / [onTapUpInside] 都会被调用。

如果分组 ID 为 null，则只对该区域自身进行命中测试。

### onTapInside

当检测到在该 [RenderTapRegion] 内部（或任何与其具有相同 [groupId] 的其他点按区域内部，如果有的话）发生按下时调用的回调。

传给该函数的 [PointerDownEvent] 就是引发本次通知的事件。如果该区域属于某个分组（即设置了 [groupId]），那么该事件也有可能发生在该区域自身范围之外，但一定会在分组中某个成员的区域范围之内。

### onTapOutside

当检测到在该 [RenderTapRegion] 及任何与其具有相同 [groupId] 的其他区域之外（如果有的话）发生按下时调用的回调。

传给该函数的 [PointerDownEvent] 就是引发本次通知的事件。如果该区域属于某个分组（即设置了 [groupId]），那么该事件也有可能发生在该区域自身范围之外，但一定会在分组中某个成员的区域范围之内。

### onTapUpInside

当检测到在该 [RenderTapRegion] 内部（或任何与其具有相同 [groupId] 的其他点按区域内部，如果有的话）发生抬起时调用的回调。

传给该函数的 [PointerUpEvent] 就是引发本次通知的事件。如果该区域属于某个分组（即设置了 [groupId]），那么该事件也有可能发生在该区域自身范围之外，但一定会在分组中某个成员的区域范围之内。

### onTapUpOutside

当检测到在该 [RenderTapRegion] 及任何与其具有相同 [groupId] 的其他区域之外（如果有的话）发生抬起时调用的回调。

传给该函数的 [PointerUpEvent] 就是引发本次通知的事件。如果该区域属于某个分组（即设置了 [groupId]），那么该事件也有可能发生在该区域自身范围之外，但一定会在分组中某个成员的区域范围之内。

### registry

无 setter
该 [RenderTapRegion] 应当注册到的注册表。

如果 [registry] 为 null，那么该区域将不会在任何地方注册，也不会执行任何点按检测。

[RenderTapRegionSurface] 就是一个 [TapRegionRegistry]。
