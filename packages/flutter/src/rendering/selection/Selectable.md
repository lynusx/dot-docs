---
title: Selectable
slug: Selectable-mixin
---

一个混入（mixin），使内容在处于 [SelectionArea] 组件下时可被用户选中。

此对象接收选择事件，且其 [value] 必须反映此 [Selectable] 当前的选区状态。当 [value] 发生变化时，该对象还必须通知其监听器。

此对象负责绘制选区高亮。

为了接收选择事件，混入者需要将自身注册到 [SelectionRegistrar]。可使用 [SelectionContainer.maybeOf] 获取选择注册器（selection registrar），并混入 [SelectionRegistrant] 以自动订阅该 [SelectionRegistrar]。

此混入通常由 [RenderObject] 混入使用。[RenderObject.paint] 方法负责推送提供给 [pushHandleLayers] 的 [LayerLink]。

{@macro flutter.rendering.SelectionHandler}

另请参阅：

- [SelectableRegion]，其中提供了选择系统的概述。

## 实例属性

### boundingBoxes

无设置器
一组 [Rect]，表示此 [Selectable] 在本地坐标系中的包围盒。

### size

无设置器
此 [Selectable] 的大小。

## 实例方法

### dispose

```dart
void dispose()
```

释放混入者持有的资源。

### getTransformTo

```dart
Matrix4 getTransformTo(RenderObject? ancestor)
```

{@macro flutter.rendering.RenderObject.getTransformTo}
