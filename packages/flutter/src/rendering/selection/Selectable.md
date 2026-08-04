---
title: Selectable
slug: Selectable-mixin
---

A mixin that can be selected by users when under a [SelectionArea] widget.

This object receives selection events and the [value] must reflect the current selection in this [Selectable]. The object must also notify its listener if the [value] ever changes.

This object is responsible for drawing the selection highlight.

In order to receive the selection event, the mixer needs to register itself to [SelectionRegistrar]s. Use [SelectionContainer.maybeOf] to get the selection registrar, and mix the [SelectionRegistrant] to subscribe to the [SelectionRegistrar] automatically.

This mixin is typically mixed by [RenderObject]s. The [RenderObject.paint] methods are responsible to push the [LayerLink]s provided to [pushHandleLayers].

{@macro flutter.rendering.SelectionHandler}

See also:
- [SelectableRegion], which provides an overview of selection system.

## 实例属性

### boundingBoxes
no setter
A list of [Rect]s that represent the bounding box of this [Selectable] in local coordinates.

### size
no setter
The size of this [Selectable].

## 实例方法

### dispose

```dart
void dispose()
```

Disposes resources held by the mixer.

### getTransformTo

```dart
Matrix4 getTransformTo(RenderObject? ancestor)
```

{@macro flutter.rendering.RenderObject.getTransformTo}

