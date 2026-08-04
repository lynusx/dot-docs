---
title: Element
slug: Element-class
---

An instantiation of a [Widget] at a particular location in the tree.

Widgets describe how to configure a subtree but the same widget can be used to configure multiple subtrees simultaneously because widgets are immutable. An [Element] represents the use of a widget to configure a specific location in the tree. Over time, the widget associated with a given element can change, for example, if the parent widget rebuilds and creates a new widget for this location.

Elements form a tree. Most elements have a unique child, but some widgets (e.g., subclasses of [RenderObjectElement]) can have multiple children.

Elements have the following lifecycle:

- The framework creates an element by calling [Widget.createElement] on the widget that will be used as the element's initial configuration.
- The framework calls [mount] to add the newly created element to the tree at a given slot in a given parent. The [mount] method is responsible for inflating any child widgets and calling [attachRenderObject] as necessary to attach any associated render objects to the render tree.
- At this point, the element is considered "active" and might appear on screen.
- At some point, the parent might decide to change the widget used to configure this element, for example because the parent rebuilt with new state. When this happens, the framework will call [update] with the new widget. The new widget will always have the same [runtimeType] and key as old widget. If the parent wishes to change the [runtimeType] or key of the widget at this location in the tree, it can do so by unmounting this element and inflating the new widget at this location.
- At some point, an ancestor might decide to remove this element (or an intermediate ancestor) from the tree, which the ancestor does by calling [deactivateChild] on itself. Deactivating the intermediate ancestor will remove that element's render object from the render tree and add this element to the [owner]'s list of inactive elements, causing the framework to call [deactivate] on this element.
- At this point, the element is considered "inactive" and will not appear on screen. An element can remain in the inactive state only until the end of the current animation frame. At the end of the animation frame, any elements that are still inactive will be unmounted.
- If the element gets reincorporated into the tree (e.g., because it or one of its ancestors has a global key that is reused), the framework will remove the element from the [owner]'s list of inactive elements, call [activate] on the element, and reattach the element's render object to the render tree. (At this point, the element is again considered "active" and might appear on screen.)
- If the element does not get reincorporated into the tree by the end of the current animation frame, the framework will call [unmount] on the element.
- At this point, the element is considered "defunct" and will not be incorporated into the tree in the future.

## 构造函数

### new

```dart
Element(Widget widget)
```

Creates an element that uses the given widget as its configuration.

Typically called by an override of [Widget.createElement].

## 静态方法

### describeElements

```dart
DiagnosticsNode describeElements(
  String name,
  Iterable<Element> elements,
)
```

Returns a list of [Element]s from the current build context to the error report.

## 实例属性

### buildScope
no setter
A [BuildScope] whose dirty [Element]s can only be rebuilt by [BuildOwner.buildScope] calls whose `context` argument is an [Element] within this [BuildScope].

The getter typically is only safe to access when this [Element] is [mounted].

The default implementation returns the parent [Element]'s [buildScope], as in most cases an [Element] is ready to rebuild as soon as its ancestors are no longer dirty. One notable exception is [LayoutBuilder]'s descendants, which must not rebuild until the incoming constraints become available. [LayoutBuilder]'s [Element] overrides [buildScope] to make none of its descendants can rebuild until the incoming constraints are known.

If you choose to override this getter to establish your own [BuildScope], to flush the dirty [Element]s in the [BuildScope] you need to manually call [BuildOwner.buildScope] with the root [Element] of your [BuildScope] when appropriate, as the Flutter framework does not try to register or manage custom [BuildScope]s.

Always return the same [BuildScope] instance if you override this getter. Changing the value returned by this getter at runtime is not supported.

The [updateChild] method ignores [buildScope]: if the parent [Element] calls [updateChild] on a child with a different [BuildScope], the child may still rebuild.

See also:

- [LayoutBuilder], a widget that establishes a custom [BuildScope].

### debugIsActive
no setter
Returns true if the Element is active.

This getter always returns false in profile and release builds. See the lifecycle documentation for [Element] for additional information.

### debugIsDefunct
no setter
Returns true if the Element is defunct.

This getter always returns false in profile and release builds. See the lifecycle documentation for [Element] for additional information.

### depth
no setter
An integer that is guaranteed to be greater than the parent's, if any. The element at the root of the tree must have a depth greater than 0.

### dirty
no setter
Returns true if the element has been marked as needing rebuilding.

The flag is true when the element is first created and after [markNeedsBuild] has been called. The flag is typically reset to false in the [performRebuild] implementation, but certain elements (that of the [LayoutBuilder] widget, for example) may choose to override [markNeedsBuild] such that it does not set the [dirty] flag to `true` when called.

### owner
override
no setter
The object that manages the lifecycle of this element.

### renderObject
no setter
The render object at (or below) this location in the tree.

If this object is a [RenderObjectElement], the render object is the one at this location in the tree. Otherwise, this getter will walk down the tree until it finds a [RenderObjectElement].

Some locations in the tree are not backed by a render object. In those cases, this getter returns null. This can happen, if the element is located outside of a [View] since only the element subtree rooted in a view has a render tree associated with it.

### renderObjectAttachingChild
no setter
Returns the child of this [Element] that will insert a [RenderObject] into an ancestor of this Element to construct the render tree.

Returns null if this Element doesn't have any children who need to attach a [RenderObject] to an ancestor of this [Element]. A [RenderObjectElement] will therefore return null because its children insert their [RenderObject]s into the [RenderObjectElement] itself and not into an ancestor of the [RenderObjectElement].

Furthermore, this may return null for [Element]s that hoist their own independent render tree and do not extend the ancestor render tree.

### slot
no setter
Information set by parent to define where this child fits in its parent's child list.

A child widget's slot is determined when the parent's [updateChild] method is called to inflate the child widget. See [RenderObjectElement] for more details on slots.

### widget
override
no setter
The configuration for this element.

Avoid overriding this field on [Element] subtypes to provide a more specific widget type (i.e. [StatelessElement] and [StatelessWidget]). Instead, cast at any call sites where the more specific type is required. This avoids significant cast overhead on the getter which is accessed throughout the framework internals during the build phase - and for which the more specific type information is not used.

## 实例方法

### activate

```dart
void activate()
```

Transition from the "inactive" to the "active" lifecycle state.

The framework calls this method when a previously deactivated element has been reincorporated into the tree. The framework does not call this method the first time an element becomes active (i.e., from the "initial" lifecycle state). Instead, the framework calls [mount] in that situation.

See the lifecycle documentation for [Element] for additional information.

Implementations of this method should start with a call to the inherited method, as in `super.activate()`.

### attachNotificationTree

```dart
void attachNotificationTree()
```

Called in [Element.mount] and [Element.activate] to register this element in the notification tree.

This method is only exposed so that [NotifiableElementMixin] can be implemented. Subclasses of [Element] that wish to respond to notifications should mix that in instead.

See also:
- [NotificationListener], a widget that allows listening to notifications.

### attachRenderObject

```dart
void attachRenderObject(Object? newSlot)
```

Add [renderObject] to the render tree at the location specified by `newSlot`.

The default implementation of this function calls [attachRenderObject] recursively on each child. The [RenderObjectElement.attachRenderObject] override does the actual work of adding [renderObject] to the render tree.

The `newSlot` argument specifies the new value for this element's [slot].

### deactivate

```dart
void deactivate()
```

Transition from the "active" to the "inactive" lifecycle state.

The framework calls this method when a previously active element is moved to the list of inactive elements. While in the inactive state, the element will not appear on screen. The element can remain in the inactive state only until the end of the current animation frame. At the end of the animation frame, if the element has not be reactivated, the framework will unmount the element.

In case of an uncaught exception when rebuild a widget subtree, the framework also calls this method on the failing subtree to make sure the widget tree is in a relatively consistent state. The deactivation of such subtrees are performed only on a best-effort basis, and the errors thrown during deactivation will not be rethrown.

This is indirectly called by [deactivateChild].

See the lifecycle documentation for [Element] for additional information.

Implementations of this method should end with a call to the inherited method, as in `super.deactivate()`.

### deactivateChild

```dart
void deactivateChild(Element child)
```

Move the given element to the list of inactive elements and detach its render object from the render tree.

This method stops the given element from being a child of this element by detaching its render object from the render tree and moving the element to the list of inactive elements.

This method (indirectly) calls [deactivate] on the child.

The caller is responsible for removing the child from its child model. Typically [deactivateChild] is called by the element itself while it is updating its child model; however, during [GlobalKey] reparenting, the new parent proactively calls the old parent's [deactivateChild], first using [forgetChild] to cause the old parent to update its child model.

### debugDeactivated

```dart
void debugDeactivated()
```

Called, in debug mode, after children have been deactivated (see [deactivate]).

This method is not called in release builds.

### debugExpectsRenderObjectForSlot

```dart
bool debugExpectsRenderObjectForSlot(Object? slot)
```

Whether the child in the provided `slot` (or one of its descendants) must insert a [RenderObject] into its ancestor [RenderObjectElement] by calling [RenderObjectElement.insertRenderObjectChild] on it.

This method is used to define non-rendering zones in the element tree (see [WidgetsBinding] for an explanation of rendering and non-rendering zones):

Most branches of the [Element] tree are expected to eventually insert a [RenderObject] into their [RenderObjectElement] ancestor to construct the render tree. However, there is a notable exception: an [Element] may expect that the occupant of a certain child slot creates a new independent render tree and therefore is not allowed to insert a render object into the existing render tree. Those elements must return false from this method for the slot in question to signal to the child in that slot that it must not call [RenderObjectElement.insertRenderObjectChild] on its ancestor.

As an example, the element backing the [ViewAnchor] returns false from this method for the [ViewAnchor.view] slot to enforce that it is occupied by e.g. a [View] widget, which will ultimately bootstrap a separate render tree for that view. Another example is the [ViewCollection] widget, which returns false for all its slots for the same reason.

Overriding this method is not common, as elements behaving in the way described above are rare.

### debugGetCreatorChain

```dart
String debugGetCreatorChain(int limit)
```

Returns a description of what caused this element to be created.

Useful for debugging the source of an element.

### debugGetDiagnosticChain

```dart
List<Element> debugGetDiagnosticChain()
```

Returns the parent chain from this element back to the root of the tree.

Useful for debug display of a tree of Elements with only nodes in the path from the root to this Element expanded.

### debugVisitOnstageChildren

```dart
void debugVisitOnstageChildren(ElementVisitor visitor)
```

Calls the argument for each child considered onstage.

Classes like [Offstage] and [Overlay] override this method to hide their children.

Being onstage affects the element's discoverability during testing when you use Flutter's [Finder] objects. For example, when you instruct the test framework to tap on a widget, by default the finder will look for onstage elements and ignore the offstage ones.

The default implementation defers to [visitChildren] and therefore treats the element as onstage.

See also:

- [Offstage] widget that hides its children.
- [Finder] that skips offstage widgets by default.
- [RenderObject.visitChildrenForSemantics], in contrast to this method, designed specifically for excluding parts of the UI from the semantics tree.

### detachRenderObject

```dart
void detachRenderObject()
```

Remove [renderObject] from the render tree.

The default implementation of this function calls [detachRenderObject] recursively on each child. The [RenderObjectElement.detachRenderObject] override does the actual work of removing [renderObject] from the render tree.

This is called by [deactivateChild].

### didChangeDependencies

```dart
void didChangeDependencies()
```

Called when a dependency of this element changes.

The [dependOnInheritedWidgetOfExactType] registers this element as depending on inherited information of the given type. When the information of that type changes at this location in the tree (e.g., because the [InheritedElement] updated to a new [InheritedWidget] and [InheritedWidget.updateShouldNotify] returned true), the framework calls this function to notify this element of the change.

### doesDependOnInheritedElement

```dart
bool doesDependOnInheritedElement(InheritedElement ancestor)
```

Returns `true` if [dependOnInheritedElement] was previously called with [ancestor].

### forgetChild

```dart
void forgetChild(Element child)
```

Remove the given child from the element's child list, in preparation for the child being reused elsewhere in the element tree.

This updates the child model such that, e.g., [visitChildren] does not walk that child anymore.

The element will still have a valid parent when this is called, and the child's [Element.slot] value will be valid in the context of that parent. After this is called, [deactivateChild] is called to sever the link to this object.

The [update] is responsible for updating or creating the new child that will replace this [child].

### inflateWidget

```dart
Element inflateWidget(Widget newWidget, Object? newSlot)
```

Create an element for the given widget and add it as a child of this element in the given slot.

This method is typically called by [updateChild] but can be called directly by subclasses that need finer-grained control over creating elements.

If the given widget has a global key and an element already exists that has a widget with that global key, this function will reuse that element (potentially grafting it from another location in the tree or reactivating it from the list of inactive elements) rather than creating a new element.

The `newSlot` argument specifies the new value for this element's [slot].

The element returned by this function will already have been mounted and will be in the "active" lifecycle state.

### markNeedsBuild

```dart
void markNeedsBuild()
```

Marks the element as dirty and adds it to the global list of widgets to rebuild in the next frame.

Since it is inefficient to build an element twice in one frame, applications and widgets should be structured so as to only mark widgets dirty during event handlers before the frame begins, not during the build itself.

### mount

```dart
void mount(Element? parent, Object? newSlot)
```

Add this element to the tree in the given slot of the given parent.

The framework calls this function when a newly created element is added to the tree for the first time. Use this method to initialize state that depends on having a parent. State that is independent of the parent can more easily be initialized in the constructor.

This method transitions the element from the "initial" lifecycle state to the "active" lifecycle state.

Subclasses that override this method are likely to want to also override [update], [visitChildren], [RenderObjectElement.insertRenderObjectChild], [RenderObjectElement.moveRenderObjectChild], and [RenderObjectElement.removeRenderObjectChild].

Implementations of this method should start with a call to the inherited method, as in `super.mount(parent, newSlot)`.

### performRebuild

```dart
void performRebuild()
```

Cause the widget to update itself.

Called by [rebuild] after the appropriate checks have been made.

The base implementation only clears the [dirty] flag.

### reassemble

```dart
void reassemble()
```

{@template flutter.widgets.Element.reassemble}
Called whenever the application is reassembled during debugging, for example during hot reload.

This method should rerun any initialization logic that depends on global state, for example, image loading from asset bundles (since the asset bundle may have changed).

This function will only be called during development. In release builds, the `ext.flutter.reassemble` hook is not available, and so this code will never execute.

Implementers should not rely on any ordering for hot reload source update, reassemble, and build methods after a hot reload has been initiated. It is possible that a [Timer] (e.g. an [Animation]) or a debugging session attached to the isolate could trigger a build with reloaded code _before_ reassemble is called. Code that expects preconditions to be set by reassemble after a hot reload must be resilient to being called out of order, e.g. by fizzling instead of throwing. That said, once reassemble is called, build will be called after it at least once.
{@endtemplate}

See also:

- [State.reassemble]
- [BindingBase.reassembleApplication]
- [Image], which uses this to reload images.

### rebuild

```dart
void rebuild({bool force = false})
```

Cause the widget to update itself. In debug builds, also verify various invariants.

Called by the [BuildOwner] when [BuildOwner.scheduleBuildFor] has been called to mark this element dirty, by [mount] when the element is first built, and by [update] when the widget has changed.

The method will only rebuild if [dirty] is true. To rebuild regardless of the [dirty] flag, set `force` to true. Forcing a rebuild is convenient from [update], during which [dirty] is false.

## When rebuilds happen

### Terminology

[Widget]s represent the configuration of [Element]s. Each [Element] has a widget, specified in [Element.widget]. The term "widget" is often used when strictly speaking "element" would be more correct.

While an [Element] has a current [Widget], over time, that widget may be replaced by others. For example, the element backing a [ColoredBox] may first have as its widget a [ColoredBox] whose [ColoredBox.color] is blue, then later be given a new [ColoredBox] whose color is green.

At any particular time, multiple [Element]s in the same tree may have the same [Widget]. For example, the same [ColoredBox] with the green color may be used in multiple places in the widget tree at the same time, each being backed by a different [Element].

### Marking an element dirty

An [Element] can be marked dirty between frames. This can happen for various reasons, including the following:

- The [State] of a [StatefulWidget] can cause its [Element] to be marked dirty by calling the [State.setState] method.

- When an [InheritedWidget] changes, descendants that have previously subscribed to it will be marked dirty.

- During a hot reload, every element is marked dirty (using [Element.reassemble]).

### Rebuilding

Dirty elements are rebuilt during the next frame. Precisely how this is done depends on the kind of element. A [StatelessElement] rebuilds by using its widget's [StatelessWidget.build] method. A [StatefulElement] rebuilds by using its widget's state's [State.build] method. A [RenderObjectElement] rebuilds by updating its [RenderObject].

In many cases, the end result of rebuilding is a single child widget or (for [MultiChildRenderObjectElement]s) a list of children widgets.

These child widgets are used to update the [widget] property of the element's child (or children) elements. The new [Widget] is considered to correspond to an existing [Element] if it has the same [Type] and [Key]. (In the case of [MultiChildRenderObjectElement]s, some effort is put into tracking widgets even when they change order; see [RenderObjectElement.updateChildren].)

If there was no corresponding previous child, this results in a new [Element] being created (using [Widget.createElement]); that element is then itself built, recursively.

If there was a child previously but the build did not provide a corresponding child to update it, then the old child is discarded (or, in cases involving [GlobalKey] reparenting, reused elsewhere in the element tree).

The most common case, however, is that there was a corresponding previous child. This is handled by asking the child [Element] to update itself using the new child [Widget]. In the case of [StatefulElement]s, this is what triggers [State.didUpdateWidget].

### Not rebuilding

Before an [Element] is told to update itself with a new [Widget], the old and new objects are compared using `operator ==`.

In general, this is equivalent to doing a comparison using [identical] to see if the two objects are in fact the exact same instance. If they are, and if the element is not already marked dirty for other reasons, then the element skips updating itself as it can determine with certainty that there would be no value in updating itself or its descendants.

It is strongly advised to avoid overriding `operator ==` on [Widget] objects. While doing so seems like it could improve performance, in practice, for non-leaf widgets, it results in O(N²) behavior. This is because by necessity the comparison would have to include comparing child widgets, and if those child widgets also implement `operator ==`, it ultimately results in a complete walk of the widget tree... which is then repeated at each level of the tree. In practice, just rebuilding is cheaper. (Additionally, if _any_ subclass of [Widget] used in an application implements `operator ==`, then the compiler cannot inline the comparison anywhere, because it has to treat the call as virtual just in case the instance happens to be one that has an overridden operator.)

Instead, the best way to avoid unnecessary rebuilds is to cache the widgets that are returned from [State.build], so that each frame the same widgets are used until such time as they change. Several mechanisms exist to encourage this: `const` widgets, for example, are a form of automatic caching (if a widget is constructed using the `const` keyword, the same instance is returned each time it is constructed with the same arguments).

Another example is the [AnimatedBuilder.child] property, which allows the non-animating parts of a subtree to remain static even as the [AnimatedBuilder.builder] callback recreates the other components.

### toStringShort

```dart
String toStringShort()
```

override
A short, textual description of this element.

### unmount

```dart
void unmount()
```

Transition from the "inactive" to the "defunct" lifecycle state.

Called when the framework determines that an inactive element will never be reactivated. At the end of each animation frame, the framework calls [unmount] on any remaining inactive elements, preventing inactive elements from remaining inactive for longer than a single animation frame.

After this function is called, the element will not be incorporated into the tree again.

Any resources this element holds should be released at this point. For example, [RenderObjectElement.unmount] calls [RenderObject.dispose] and nulls out its reference to the render object.

See the lifecycle documentation for [Element] for additional information.

Implementations of this method should end with a call to the inherited method, as in `super.unmount()`.

### update

```dart
void update(covariant Widget newWidget)
```

Change the widget used to configure this element.

The framework calls this function when the parent wishes to use a different widget to configure this element. The new widget is guaranteed to have the same [runtimeType] as the old widget.

This function is called only during the "active" lifecycle state.

### updateChild

```dart
Element? updateChild(
  Element? child,
  Widget? newWidget,
  Object? newSlot,
)
```

Update the given child with the given new configuration.

This method is the core of the widgets system. It is called each time we are to add, update, or remove a child based on an updated configuration.

The `newSlot` argument specifies the new value for this element's [slot].

If the `child` is null, and the `newWidget` is not null, then we have a new child for which we need to create an [Element], configured with `newWidget`.

If the `newWidget` is null, and the `child` is not null, then we need to remove it because it no longer has a configuration.

If neither are null, then we need to update the `child`'s configuration to be the new configuration given by `newWidget`. If `newWidget` can be given to the existing child (as determined by [Widget.canUpdate]), then it is so given. Otherwise, the old child needs to be disposed and a new child created for the new configuration.

If both are null, then we don't have a child and won't have a child, so we do nothing.

The [updateChild] method returns the new child, if it had to create one, or the child that was passed in, if it just had to update the child, or null, if it removed the child and did not replace it.

The following table summarizes the above:

|                     | **newWidget == null**  | **newWidget != null**   | | :-----------------: | :--------------------- | :---------------------- | |  **child == null**  |  Returns null.         |  Returns new [Element]. | |  **child != null**  |  Old child is removed, returns null. | Old child updated if possible, returns child or new [Element]. |

The `newSlot` argument is used only if `newWidget` is not null. If `child` is null (or if the old child cannot be updated), then the `newSlot` is given to the new [Element] that is created for the child, via [inflateWidget]. If `child` is not null (and the old child _can_ be updated), then the `newSlot` is given to [updateSlotForChild] to update its slot, in case it has moved around since it was last built.

See the [RenderObjectElement] documentation for more information on slots.

### updateChildren

```dart
List<Element> updateChildren(
  List<Element> oldChildren,
  List<Widget> newWidgets, {
  Set<Element>? forgottenChildren,
  List<Object?>? slots,
})
```

Updates the children of this element to use new widgets.

Attempts to update the given old children list using the given new widgets, removing obsolete elements and introducing new ones as necessary, and then returns the new child list.

During this function the `oldChildren` list must not be modified. If the caller wishes to remove elements from `oldChildren` reentrantly while this function is on the stack, the caller can supply a `forgottenChildren` argument, which can be modified while this function is on the stack. Whenever this function reads from `oldChildren`, this function first checks whether the child is in `forgottenChildren`. If it is, the function acts as if the child was not in `oldChildren`.

This function is a convenience wrapper around [updateChild], which updates each individual child. If `slots` is non-null, the value for the `newSlot` argument of [updateChild] is retrieved from that list using the index that the currently processed `child` corresponds to in the `newWidgets` list (`newWidgets` and `slots` must have the same length). If `slots` is null, an [IndexedSlot<Element>] is used as the value for the `newSlot` argument. In that case, [IndexedSlot.index] is set to the index that the currently processed `child` corresponds to in the `newWidgets` list and [IndexedSlot.value] is set to the [Element] of the previous widget in that list (or null if it is the first child).

When the [slot] value of an [Element] changes, its associated [renderObject] needs to move to a new position in the child list of its parents. If that [RenderObject] organizes its children in a linked list (as is done by the [ContainerRenderObjectMixin]) this can be implemented by re-inserting the child [RenderObject] into the list after the [RenderObject] associated with the [Element] provided as [IndexedSlot.value] in the [slot] object.

Using the previous sibling as a [slot] is not enough, though, because child [RenderObject]s are only moved around when the [slot] of their associated [RenderObjectElement]s is updated. When the order of child [Element]s is changed, some elements in the list may move to a new index but still have the same previous sibling. For example, when `[e1, e2, e3, e4]` is changed to `[e1, e3, e4, e2]` the element e4 continues to have e3 as a previous sibling even though its index in the list has changed and its [RenderObject] needs to move to come before e2's [RenderObject]. In order to trigger this move, a new [slot] value needs to be assigned to its [Element] whenever its index in its parent's child list changes. Using an [IndexedSlot<Element>] achieves exactly that and also ensures that the underlying parent [RenderObject] knows where a child needs to move to in a linked list by providing its new previous sibling.

### updateSlot

```dart
void updateSlot(Object? newSlot)
```

Called by [updateSlotForChild] when the framework needs to change the slot that this [Element] occupies in its ancestor.

### updateSlotForChild

```dart
void updateSlotForChild(Element child, Object? newSlot)
```

Change the slot that the given child occupies in its parent.

Called by [MultiChildRenderObjectElement], and other [RenderObjectElement] subclasses that have multiple children, when child moves from one position to another in this element's child list.

### visitChildElements

```dart
void visitChildElements(ElementVisitor visitor)
```

override
Wrapper around [visitChildren] for [BuildContext].

### visitChildren

```dart
void visitChildren(ElementVisitor visitor)
```

Calls the argument for each child. Must be overridden by subclasses that support having children.

There is no guaranteed order in which the children will be visited, though it should be consistent over time.

Calling this during build is dangerous: the child list might still be being updated at that point, so the children might not be constructed yet, or might be old children that are going to be replaced. This method should only be called if it is provable that the children are available.

## 操作符

### ==

```dart
bool operator ==(Object other)
```

override
Compare two widgets for equality.

When a widget is rebuilt with another that compares equal according to `operator ==`, it is assumed that the update is redundant and the work to update that branch of the tree is skipped.

It is generally discouraged to override `operator ==` on any widget that has children, since a correct implementation would have to defer to the children's equality operator also, and that is an O(N²) operation: each child would need to itself walk all its children, each step of the tree.

It is sometimes reasonable for a leaf widget (one with no children) to implement this method, if rebuilding the widget is known to be much more expensive than checking the widgets' parameters for equality and if the widget is expected to often be rebuilt with identical parameters.

In general, however, it is more efficient to cache the widgets used in a build method if it is known that they will not change.

