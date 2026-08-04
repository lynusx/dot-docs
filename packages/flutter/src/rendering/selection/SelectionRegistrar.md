---
title: SelectionRegistrar
slug: SelectionRegistrar-class
---

A registrar that keeps track of [Selectable]s in the subtree.

A [Selectable] is only included in the [SelectableRegion] if they are registered with a [SelectionRegistrar]. Once a [Selectable] is registered, it will receive [SelectionEvent]s in [SelectionHandler.dispatchSelectionEvent].

Use [SelectionContainer.maybeOf] to get the immediate [SelectionRegistrar] in the ancestor chain above the build context.

See also:
- [SelectableRegion], which provides an overview of the selection system.
- [SelectionRegistrarScope], which hosts the [SelectionRegistrar] for the subtree.
- [SelectionRegistrant], which auto registers the object with the mixin to [SelectionRegistrar].

## 实例方法

### add

```dart
void add(Selectable selectable)
```

Adds the [selectable] into the registrar.

A [Selectable] must register with the [SelectionRegistrar] in order to receive selection events.

### remove

```dart
void remove(Selectable selectable)
```

Removes the [selectable] from the registrar.

A [Selectable] must unregister itself if it is removed from the rendering tree.

