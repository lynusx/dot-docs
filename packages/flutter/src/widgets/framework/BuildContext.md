---
title: BuildContext
slug: BuildContext-class
---

A handle to the location of a widget in the widget tree.

This class presents a set of methods that can be used from [StatelessWidget.build] methods and from methods on [State] objects.

[BuildContext] objects are passed to [WidgetBuilder] functions (such as [StatelessWidget.build]), and are available from the [State.context] member. Some static functions (e.g. [showDialog], [Theme.of], and so forth) also take build contexts so that they can act on behalf of the calling widget, or obtain data specifically for the given context.

Each widget has its own [BuildContext], which becomes the parent of the widget returned by the [StatelessWidget.build] or [State.build] function. (And similarly, the parent of any children for [RenderObjectWidget]s.)

In particular, this means that within a build method, the build context of the widget which has the build method is not the same as the build context of the widgets returned by the build method. This can lead to some tricky cases. For example, [Theme.of(context)] looks for the nearest enclosing [Theme] of the given build context. If a build method for a widget Q includes a [Theme] within its returned widget tree, and attempts to use [Theme.of] passing its own context, the build method for Q will not find that [Theme] object. It will instead find whatever [Theme] was an ancestor to the widget Q. If the build context for a subpart of the returned tree is needed, a [Builder] widget can be used: the build context passed to the [Builder.builder] callback will be that of the [Builder] itself.

For example, in the following snippet, the [ScaffoldState.showBottomSheet] method is called on the [Scaffold] widget that the build method itself creates. If a [Builder] had not been used, and instead the `context` argument of the build method itself had been used, no [Scaffold] would have been found, and the [Scaffold.of] function would have returned null.

```dart
@override
Widget build(BuildContext context) {
  // here, Scaffold.of(context) returns null
  return Scaffold(
    appBar: AppBar(title: const Text('Demo')),
    body: Builder(
      builder: (BuildContext context) {
        return TextButton(
          child: const Text('BUTTON'),
          onPressed: () {
            Scaffold.of(context).showBottomSheet(
              (BuildContext context) {
                return Container(
                  alignment: Alignment.center,
                  height: 200,
                  color: Colors.amber,
                  child: Center(
                    child: Column(
                      mainAxisSize: MainAxisSize.min,
                      children: <Widget>[
                        const Text('BottomSheet'),
                        ElevatedButton(
                          child: const Text('Close BottomSheet'),
                          onPressed: () {
                            Navigator.pop(context);
                          },
                        )
                      ],
                    ),
                  ),
                );
              },
            );
          },
        );
      },
    )
  );
}
```

The [BuildContext] for a particular widget can change location over time as the widget is moved around the tree. Because of this, values returned from the methods on this class should not be cached beyond the execution of a single synchronous function.

{@youtube 560 315 https://www.youtube.com/watch?v=rIaaH87z1-g}

Avoid storing instances of [BuildContext]s because they may become invalid if the widget they are associated with is unmounted from the widget tree.
{@template flutter.widgets.BuildContext.asynchronous_gap}
If a [BuildContext] is used across an asynchronous gap (i.e. after performing an asynchronous operation), consider checking [mounted] to determine whether the context is still valid before interacting with it:

```dart
  @override
  Widget build(BuildContext context) {
    return OutlinedButton(
      onPressed: () async {
        await Future<void>.delayed(const Duration(seconds: 1));
        if (context.mounted) {
          Navigator.of(context).pop();
        }
      },
      child: const Text('Delayed pop'),
    );
  }
```
{@endtemplate}

[BuildContext] objects are actually [Element] objects. The [BuildContext] interface is used to discourage direct manipulation of [Element] objects.

## 实例属性

### debugDoingBuild
no setter
Whether the [widget] is currently updating the widget or render tree.

For [StatefulWidget]s and [StatelessWidget]s this flag is true while their respective build methods are executing. [RenderObjectWidget]s set this to true while creating or configuring their associated [RenderObject]s. Other [Widget] types may set this to true for conceptually similar phases of their lifecycle.

When this is true, it is safe for [widget] to establish a dependency to an [InheritedWidget] by calling [dependOnInheritedElement] or [dependOnInheritedWidgetOfExactType].

Accessing this flag in release mode is not valid.

### mounted
no setter
Whether the [Widget] this context is associated with is currently mounted in the widget tree.

Accessing the properties of the [BuildContext] or calling any methods on it is only valid while mounted is true. If mounted is false, assertions will trigger.

Once unmounted, a given [BuildContext] will never become mounted again.

{@macro flutter.widgets.BuildContext.asynchronous_gap}

### owner
no setter
The [BuildOwner] for this context. The [BuildOwner] is in charge of managing the rendering pipeline for this context.

### size
no setter
The size of the [RenderBox] returned by [findRenderObject].

This getter will only return a valid result after the layout phase is complete. It is therefore not valid to call this from a build method. It should only be called from paint callbacks or interaction event handlers (e.g. gesture callbacks).

For details on the different phases of a frame, see the discussion at [WidgetsBinding.drawFrame].

This getter will only return a valid result if [findRenderObject] actually returns a [RenderBox]. If [findRenderObject] returns a render object that is not a subtype of [RenderBox] (e.g., [RenderView]), this getter will throw an exception in debug mode and will return null in release mode.

Calling this getter is theoretically relatively expensive (O(N) in the depth of the tree), but in practice is usually cheap because the tree usually has many render objects and therefore the distance to the nearest render object is usually short.

### widget
no setter
The current configuration of the [Element] that is this [BuildContext].

## 实例方法

### dependOnInheritedElement

```dart
InheritedWidget dependOnInheritedElement(
  InheritedElement ancestor, {
  Object? aspect,
})
```

Registers this build context with [ancestor] such that when [ancestor]'s widget changes this build context is rebuilt.

Returns `ancestor.widget`.

This method is rarely called directly. Most applications should use [dependOnInheritedWidgetOfExactType], which calls this method after finding the appropriate [InheritedElement] ancestor.

All of the qualifications about when [dependOnInheritedWidgetOfExactType] can be called apply to this method as well.

### dependOnInheritedWidgetOfExactType

```dart
T? dependOnInheritedWidgetOfExactType({Object? aspect})
```

Returns the nearest widget of the given type `T` and creates a dependency on it, or null if no appropriate widget is found.

The widget found will be a concrete [InheritedWidget] subclass, and calling [dependOnInheritedWidgetOfExactType] registers this build context with the returned widget. When that widget changes (or a new widget of that type is introduced, or the widget goes away), this build context is rebuilt so that it can obtain new values from that widget.

{@template flutter.widgets.BuildContext.dependOnInheritedWidgetOfExactType}
This is typically called implicitly from `of()` static methods, e.g. [Theme.of].

This method should not be called from widget constructors or from [State.initState] methods. While calling this method effectively registers the [BuildContext] as a dependent for future rebuilds, the constructor and [State.initState] are lifecycle-locked and only execute once during the initial creation of the element.

If an inherited value changes later, the framework will correctly trigger the [State.build] method to run again, but it cannot re-run the constructor or [State.initState]. Consequently, if any internal variables, controllers, or side effects were initialized using a "snapshot" of the inherited value in those one-time methods, they will retain their original, now-obsolete values. This leads to a state desynchronization where the widget's [State.build] method might be using updated data while its internal logic remains bound to stale data captured during [State.initState].

To ensure the widget stays in sync, call this (directly or indirectly) from build methods, layout and paint callbacks, or from [State.didChangeDependencies].

[State.didChangeDependencies] is called immediately after [State.initState] and is re-invoked whenever the inherited widget this context depends on changes, until the next time the widget or one of its ancestors is moved (for example, because an ancestor is added or removed). This allows the [State] to update internal variables or perform initialization logic that depends on the inherited value before [State.build] is called.

This method should not be called from [State.dispose] because the element tree is no longer stable at that time. To refer to an ancestor from that method, save a reference to the ancestor in [State.didChangeDependencies]. It is safe to use this method from [State.deactivate], which is called whenever the widget is removed from the tree.

It is also possible to call this method from interaction event handlers (e.g. gesture callbacks) or timers, to obtain a value once, as long as that value is not cached and/or reused later.

Calling this method is O(1) with a small constant factor, but will lead to the widget being rebuilt more often.

The [aspect] parameter is only used when `T` is an [InheritedWidget] subclasses that supports partial updates, like [InheritedModel]. It specifies what "aspect" of the inherited widget this context depends on.
{@endtemplate}

### describeElement

```dart
DiagnosticsNode describeElement(
  String name, {
  DiagnosticsTreeStyle style = DiagnosticsTreeStyle.errorProperty,
})
```

Returns a description of the [Element] associated with the current build context.

The `name` is typically something like "The element being rebuilt was".

See also:

- [Element.describeElements], which can be used to describe a list of elements.

### describeMissingAncestor

```dart
List<DiagnosticsNode> describeMissingAncestor({
  required Type expectedAncestorType,
})
```

Adds a description of a specific type of widget missing from the current build context's ancestry tree.

You can find an example of using this method in [debugCheckHasMaterial].

### describeOwnershipChain

```dart
DiagnosticsNode describeOwnershipChain(String name)
```

Adds a description of the ownership chain from a specific [Element] to the error report.

The ownership chain is useful for debugging the source of an element.

### describeWidget

```dart
DiagnosticsNode describeWidget(
  String name, {
  DiagnosticsTreeStyle style = DiagnosticsTreeStyle.errorProperty,
})
```

Returns a description of the [Widget] associated with the current build context.

The `name` is typically something like "The widget being rebuilt was".

### dispatchNotification

```dart
void dispatchNotification(Notification notification)
```

Start bubbling this notification at the given build context.

The notification will be delivered to any [NotificationListener] widgets with the appropriate type parameters that are ancestors of the given [BuildContext].

### findAncestorRenderObjectOfType

```dart
T? findAncestorRenderObjectOfType()
```

Returns the [RenderObject] object of the nearest ancestor [RenderObjectWidget] widget that is an instance of the given type `T`.

{@template flutter.widgets.BuildContext.findAncestorRenderObjectOfType}
This should not be used from build methods, because the build context will not be rebuilt if the value that would be returned by this method changes. In general, [dependOnInheritedWidgetOfExactType] is more appropriate for such cases. This method is useful only in esoteric cases where a widget needs to cause an ancestor to change its layout or paint behavior. For example, it is used by [Material] so that [InkWell] widgets can trigger the ink splash on the [Material]'s actual render object.

Calling this method is relatively expensive (O(N) in the depth of the tree). Only call this method if the distance from this widget to the desired ancestor is known to be small and bounded.

This method should not be called from [State.deactivate] or [State.dispose] because the widget tree is no longer stable at that time. To refer to an ancestor from one of those methods, save a reference to the ancestor by calling [findAncestorRenderObjectOfType] in [State.didChangeDependencies].
{@endtemplate}

### findAncestorStateOfType

```dart
T? findAncestorStateOfType()
```

Returns the [State] object of the nearest ancestor [StatefulWidget] widget that is an instance of the given type `T`.

{@template flutter.widgets.BuildContext.findAncestorStateOfType}
This should not be used from build methods, because the build context will not be rebuilt if the value that would be returned by this method changes. In general, [dependOnInheritedWidgetOfExactType] is more appropriate for such cases. This method is useful for changing the state of an ancestor widget in a one-off manner, for example, to cause an ancestor scrolling list to scroll this build context's widget into view, or to move the focus in response to user interaction.

In general, though, consider using a callback that triggers a stateful change in the ancestor rather than using the imperative style implied by this method. This will usually lead to more maintainable and reusable code since it decouples widgets from each other.

Calling this method is relatively expensive (O(N) in the depth of the tree). Only call this method if the distance from this widget to the desired ancestor is known to be small and bounded.

This method should not be called from [State.deactivate] or [State.dispose] because the widget tree is no longer stable at that time. To refer to an ancestor from one of those methods, save a reference to the ancestor by calling [findAncestorStateOfType] in [State.didChangeDependencies].
{@endtemplate}

{@tool snippet}

```dart
ScrollableState? scrollable = context.findAncestorStateOfType<ScrollableState>();
```
{@end-tool}

### findAncestorWidgetOfExactType

```dart
T? findAncestorWidgetOfExactType()
```

Returns the nearest ancestor widget of the given type `T`, which must be the type of a concrete [Widget] subclass.

{@template flutter.widgets.BuildContext.findAncestorWidgetOfExactType}
In general, [dependOnInheritedWidgetOfExactType] is more useful, since inherited widgets will trigger consumers to rebuild when they change. This method is appropriate when used in interaction event handlers (e.g. gesture callbacks) or for performing one-off tasks such as asserting that you have or don't have a widget of a specific type as an ancestor. The return value of a Widget's build method should not depend on the value returned by this method, because the build context will not rebuild if the return value of this method changes. This could lead to a situation where data used in the build method changes, but the widget is not rebuilt.

Calling this method is relatively expensive (O(N) in the depth of the tree). Only call this method if the distance from this widget to the desired ancestor is known to be small and bounded.

This method should not be called from [State.deactivate] or [State.dispose] because the widget tree is no longer stable at that time. To refer to an ancestor from one of those methods, save a reference to the ancestor by calling [findAncestorWidgetOfExactType] in [State.didChangeDependencies].

Returns null if a widget of the requested type does not appear in the ancestors of this context.
{@endtemplate}

### findRenderObject

```dart
RenderObject? findRenderObject()
```

The current [RenderObject] for the widget. If the widget is a [RenderObjectWidget], this is the render object that the widget created for itself. Otherwise, it is the render object of the first descendant [RenderObjectWidget].

This method will only return a valid result after the build phase is complete. It is therefore not valid to call this from a build method. It should only be called from interaction event handlers (e.g. gesture callbacks) or layout or paint callbacks. It is also not valid to call if [State.mounted] returns false.

If the render object is a [RenderBox], which is the common case, then the size of the render object can be obtained from the [size] getter. This is only valid after the layout phase, and should therefore only be examined from paint callbacks or interaction event handlers (e.g. gesture callbacks).

For details on the different phases of a frame, see the discussion at [WidgetsBinding.drawFrame].

Calling this method is theoretically relatively expensive (O(N) in the depth of the tree), but in practice is usually cheap because the tree usually has many render objects and therefore the distance to the nearest render object is usually short.

### findRootAncestorStateOfType

```dart
T? findRootAncestorStateOfType()
```

Returns the [State] object of the furthest ancestor [StatefulWidget] widget that is an instance of the given type `T`.

{@template flutter.widgets.BuildContext.findRootAncestorStateOfType}
Functions the same way as [findAncestorStateOfType] but keeps visiting subsequent ancestors until there are none of the type instance of `T` remaining. Then returns the last one found.

This operation is O(N) as well though N is the entire widget tree rather than a subtree.
{@endtemplate}

### getElementForInheritedWidgetOfExactType

```dart
InheritedElement? getElementForInheritedWidgetOfExactType()
```

Obtains the element corresponding to the nearest widget of the given type `T`, which must be the type of a concrete [InheritedWidget] subclass.

Returns null if no such element is found.

{@template flutter.widgets.BuildContext.getElementForInheritedWidgetOfExactType}
Calling this method is O(1) with a small constant factor.

This method does not establish a relationship with the target in the way that [dependOnInheritedWidgetOfExactType] does.

This method should not be called from [State.dispose] because the element tree is no longer stable at that time. To refer to an ancestor from that method, save a reference to the ancestor by calling [dependOnInheritedWidgetOfExactType] in [State.didChangeDependencies]. It is safe to use this method from [State.deactivate], which is called whenever the widget is removed from the tree.
{@endtemplate}

### getInheritedWidgetOfExactType

```dart
T? getInheritedWidgetOfExactType()
```

Returns the nearest widget of the given [InheritedWidget] subclass `T` or null if an appropriate ancestor is not found.

{@template flutter.widgets.BuildContext.getInheritedWidgetOfExactType}
This method does not introduce a dependency the way that the more typical [dependOnInheritedWidgetOfExactType] does, so this context will not be rebuilt if the [InheritedWidget] changes. This function is meant for those uncommon use cases where a dependency is undesirable.

This method should not be called from [State.dispose] because the element tree is no longer stable at that time. To refer to an ancestor from that method, save a reference to the ancestor in [State.didChangeDependencies]. It is safe to use this method from [State.deactivate], which is called whenever the widget is removed from the tree.

It is also possible to call this method from interaction event handlers (e.g. gesture callbacks) or timers, to obtain a value once, as long as that value is not cached and/or reused later.

Calling this method is O(1) with a small constant factor.
{@endtemplate}

### visitAncestorElements

```dart
void visitAncestorElements(ConditionalElementVisitor visitor)
```

Walks the ancestor chain, starting with the parent of this build context's widget, invoking the argument for each ancestor.

{@template flutter.widgets.BuildContext.visitAncestorElements}
The callback is given a reference to the ancestor widget's corresponding [Element] object. The walk stops when it reaches the root widget or when the callback returns false. The callback must not return null.

This is useful for inspecting the widget tree.

Calling this method is relatively expensive (O(N) in the depth of the tree).

This method should not be called from [State.deactivate] or [State.dispose] because the element tree is no longer stable at that time. To refer to an ancestor from one of those methods, save a reference to the ancestor by calling [visitAncestorElements] in [State.didChangeDependencies].
{@endtemplate}

### visitChildElements

```dart
void visitChildElements(ElementVisitor visitor)
```

Walks the children of this widget.

{@template flutter.widgets.BuildContext.visitChildElements}
This is useful for applying changes to children after they are built without waiting for the next frame, especially if the children are known, and especially if there is exactly one child (as is always the case for [StatefulWidget]s or [StatelessWidget]s).

Calling this method is very cheap for build contexts that correspond to [StatefulWidget]s or [StatelessWidget]s (O(1), since there's only one child).

Calling this method is potentially expensive for build contexts that correspond to [RenderObjectWidget]s (O(N) in the number of children).

Calling this method recursively is extremely expensive (O(N) in the number of descendants), and should be avoided if possible. Generally it is significantly cheaper to use an [InheritedWidget] and have the descendants pull data down, than it is to use [visitChildElements] recursively to push data down to them.
{@endtemplate}

