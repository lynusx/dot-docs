---
title: BuildOwner
slug: BuildOwner-class
---

Manager class for the widgets framework.

This class tracks which widgets need rebuilding, and handles other tasks that apply to widget trees as a whole, such as managing the inactive element list for the tree and triggering the "reassemble" command when necessary during hot reload when debugging.

The main build owner is typically owned by the [WidgetsBinding], and is driven from the operating system along with the rest of the build/layout/paint pipeline.

Additional build owners can be built to manage off-screen widget trees.

To assign a build owner to a tree, use the [RootElementMixin.assignOwner] method on the root element of the widget tree.

{@tool dartpad}
This example shows how to build an off-screen widget tree used to measure the layout size of the rendered tree. For some use cases, the simpler [Offstage] widget may be a better alternative to this approach.

** See code in examples/api/lib/widgets/framework/build_owner.0.dart **
{@end-tool}

## 构造函数

### new

```dart
BuildOwner({VoidCallback? onBuildScheduled, FocusManager? focusManager})
```

Creates an object that manages widgets.

If the `focusManager` argument is not specified or is null, this will construct a new [FocusManager] and register its global input handlers via [FocusManager.registerGlobalHandlers], which will modify static state. Callers wishing to avoid altering this state can explicitly pass a focus manager here.

## 实例属性

### debugBuilding
no setter
Whether this widget tree is in the build phase.

Only valid when asserts are enabled.

### focusManager
The object in charge of the focus tree.

Rarely used directly. Instead, consider using [FocusScope.of] to obtain the [FocusScopeNode] for a given [BuildContext].

See [FocusManager] for more details.

This field will default to a [FocusManager] that has registered its global input handlers via [FocusManager.registerGlobalHandlers]. Callers wishing to avoid registering those handlers (and modifying the associated static state) can explicitly pass a focus manager to the [BuildOwner.new] constructor.

### globalKeyCount
no setter
The number of [GlobalKey] instances that are currently associated with [Element]s that have been built by this build owner.

### onBuildScheduled
Called on each build pass when the first buildable element is marked dirty.

## 实例方法

### buildScope

```dart
void buildScope(Element context, [VoidCallback? callback])
```

Establishes a scope for updating the widget tree, and calls the given `callback`, if any. Then, builds all the elements that were marked as dirty using [scheduleBuildFor], in depth order.

This mechanism prevents build methods from transitively requiring other build methods to run, potentially causing infinite loops.

The dirty list is processed after `callback` returns, building all the elements that were marked as dirty using [scheduleBuildFor], in depth order. If elements are marked as dirty while this method is running, they must be deeper than the `context` node, and deeper than any previously-built node in this pass.

To flush the current dirty list without performing any other work, this function can be called with no callback. This is what the framework does each frame, in [WidgetsBinding.drawFrame].

Only one [buildScope] can be active at a time.

A [buildScope] implies a [lockState] scope as well.

To print a console message every time this method is called, set [debugPrintBuildScope] to true. This is useful when debugging problems involving widgets not getting marked dirty, or getting marked dirty too often.

### finalizeTree

```dart
void finalizeTree()
```

Complete the element build pass by unmounting any elements that are no longer active.

This is called by [WidgetsBinding.drawFrame].

In debug mode, this also runs some sanity checks, for example checking for duplicate global keys.

### lockState

```dart
void lockState(VoidCallback callback)
```

Establishes a scope in which calls to [State.setState] are forbidden, and calls the given `callback`.

This mechanism is used to ensure that, for instance, [State.dispose] does not call [State.setState].

### reassemble

```dart
void reassemble(Element root)
```

Cause the entire subtree rooted at the given [Element] to be entirely rebuilt. This is used by development tools when the application code has changed and is being hot-reloaded, to cause the widget tree to pick up any changed implementations.

This is expensive and should not be called except during development.

### scheduleBuildFor

```dart
void scheduleBuildFor(Element element)
```

Adds an element to the dirty elements list so that it will be rebuilt when [WidgetsBinding.drawFrame] calls [buildScope].

