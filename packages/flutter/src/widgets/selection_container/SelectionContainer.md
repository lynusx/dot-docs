---
title: SelectionContainer
slug: SelectionContainer-class
---

A container that handles [SelectionEvent]s for the [Selectable]s in the subtree.

This widget is useful when one wants to customize selection behaviors for a group of [Selectable]s

The state of this container is a single selectable and will register itself to the [registrar] if provided. Otherwise, it will register to the [SelectionRegistrar] from the context. Consider using a [SelectionArea] widget to provide a root registrar.

The containers handle the [SelectionEvent]s from the registered [SelectionRegistrar] and delegate the events to the [delegate].

This widget uses [SelectionRegistrarScope] to host the [delegate] as the [SelectionRegistrar] for the subtree to collect the [Selectable]s, and [SelectionEvent]s received by this container are sent to the [delegate] using the [SelectionHandler] API of the delegate.

{@tool dartpad}
This sample demonstrates how to create a [SelectionContainer] that only allows selecting everything or nothing with no partial selection.

** See code in examples/api/lib/material/selection_container/selection_container.0.dart **
{@end-tool}

See also:
- [SelectableRegion], which provides an overview of the selection system.
- [SelectionContainer.disabled], which disable selection for a subtree.

## 构造函数

### new

```dart
const SelectionContainer({
  Key? key,
  SelectionRegistrar? registrar,
  required SelectionContainerDelegate? delegate,
  required Widget child,
})
```

Creates a selection container to collect the [Selectable]s in the subtree.

If [registrar] is not provided, this selection container gets the [SelectionRegistrar] from the context instead.

### disabled

```dart
const SelectionContainer.disabled({Key? key, required Widget child})
```

Creates a selection container that disables selection for the subtree.

{@tool dartpad}
This sample demonstrates how to disable selection for a Text under a SelectionArea.

** See code in examples/api/lib/material/selection_container/selection_container_disabled.0.dart **
{@end-tool}

## 静态方法

### maybeOf

```dart
SelectionRegistrar? maybeOf(BuildContext context)
```

Gets the immediate ancestor [SelectionRegistrar] of the [BuildContext].

If this returns null, either there is no [SelectionContainer] above the [BuildContext] or the immediate [SelectionContainer] is not enabled.

## 实例属性

### child
{@macro flutter.widgets.ProxyWidget.child}

### delegate
The delegate for [SelectionEvent]s sent to this selection container.

The [Selectable]s in the subtree are added or removed from this delegate using [SelectionRegistrar] API.

This delegate is responsible for updating the selections for the selectables under this widget.

### registrar
The [SelectionRegistrar] this container is registered to.

If null, this widget gets the [SelectionRegistrar] from the current context.

