---
title: FocusAttachment
slug: FocusAttachment-class
---

An attachment point for a [FocusNode].

Using a [FocusAttachment] is rarely needed, unless building something akin to the [Focus] or [FocusScope] widgets from scratch.

Once created, a [FocusNode] must be attached to the widget tree by its _host_ [StatefulWidget] via a [FocusAttachment] object. [FocusAttachment]s are owned by the [StatefulWidget] that hosts a [FocusNode] or [FocusScopeNode]. There can be multiple [FocusAttachment]s for each [FocusNode], but the node will only ever be attached to one of them at a time.

This attachment is created by calling [FocusNode.attach], usually from the host widget's [State.initState] method. If the widget is updated to have a different focus node, then the new node needs to be attached in [State.didUpdateWidget], after calling [detach] on the previous [FocusAttachment]. Once detached, the attachment is defunct and will no longer make changes to the [FocusNode] through [reparent].

Without these attachment points, it would be possible for a focus node to simultaneously be attached to more than one part of the widget tree during the build stage.

## 构造函数

### _

```dart
FocusAttachment._(FocusNode _node)
```

A private constructor, because [FocusAttachment]s are only to be created by [FocusNode.attach].

## 实例属性

### isAttached
no setter
Returns true if the associated node is attached to this attachment.

It is possible to be attached to the widget tree, but not be placed in the focus tree (i.e. to not have a parent yet in the focus tree).

## 实例方法

### detach

```dart
void detach()
```

Detaches the [FocusNode] this attachment point is associated with from the focus tree, and disconnects it from this attachment point.

Calling [FocusNode.dispose] will also automatically detach the node.

### reparent

```dart
void reparent({FocusNode? parent})
```

Ensures that the [FocusNode] attached at this attachment point has the proper parent node, changing it if necessary.

If given, ensures that the given [parent] node is the parent of the node that is attached at this attachment point, changing it if necessary. However, it is usually not necessary to supply an explicit parent, since [reparent] will use [Focus.of] to determine the correct parent node for the context given in [FocusNode.attach].

If [isAttached] is false, then calling this method does nothing.

Should be called whenever the associated widget is rebuilt in order to maintain the focus hierarchy.

A [StatefulWidget] that hosts a [FocusNode] should call this method on the node it hosts during its [State.build] or [State.didChangeDependencies] methods in case the widget is moved from one location in the tree to another location that has a different [FocusScope] or context.

The optional [parent] argument must be supplied when not using [Focus] and [FocusScope] widgets to build the focus tree, or if there is a need to supply the parent explicitly (which are both uncommon).

