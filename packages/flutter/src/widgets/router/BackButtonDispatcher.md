---
title: BackButtonDispatcher
slug: BackButtonDispatcher-class
---

Report to a [Router] when the user taps the back button on platforms that support back buttons (such as Android).

When [Router] widgets are nested, consider using a [ChildBackButtonDispatcher], passing it the parent [BackButtonDispatcher], so that the back button requests get dispatched to the appropriate [Router]. To make this work properly, it's important that whenever a [Router] thinks it should get the back button messages (e.g. after the user taps inside it), it calls [takePriority] on its [BackButtonDispatcher] (or [ChildBackButtonDispatcher]) instance.

The class takes a single callback, which must return a [Future<bool>]. The callback's semantics match [WidgetsBindingObserver.didPopRoute]'s, namely, the callback should return a future that completes to true if it can handle the pop request, and a future that completes to false otherwise.

## 实例方法

### createChildBackButtonDispatcher

```dart
ChildBackButtonDispatcher createChildBackButtonDispatcher()
```

Creates a [ChildBackButtonDispatcher] that is a direct descendant of this back button dispatcher.

To participate in handling the pop route request, call the [takePriority] on the [ChildBackButtonDispatcher] created from this method.

When the pop route request is handled by this back button dispatcher, it propagate the request to its direct descendants that have called the [takePriority] method. If there are multiple candidates, the latest one that called the [takePriority] wins the right to handle the request. If the latest one does not handle the request (by returning a future of false in [ChildBackButtonDispatcher.notifiedByParent]), the second latest one will then have the right to handle the request. This dispatcher continues finding the next candidate until there are no more candidates and finally handles the request itself.

### deferTo

```dart
void deferTo(ChildBackButtonDispatcher child)
```

Mark the given child as taking priority over this object and the other children.

This causes [invokeCallback] to defer to the given child instead of calling this object's callback.

Children are stored in a list, so that if the current child is removed using [forget], a previous child will return to take its place. When [takePriority] is called, the list is cleared.

Calling this again without first calling [forget] moves the child back to the head of the list.

The [BackButtonDispatcher] must have a listener registered before it can be told to defer to a child.

### forget

```dart
void forget(ChildBackButtonDispatcher child)
```

Causes the given child to be removed from the list of children to which this object might defer, as if [deferTo] had never been called for that child.

This should only be called once per child, even if [deferTo] was called multiple times for that child.

If no children are left in the list, this object will stop deferring to its children. (This is not the same as calling [takePriority], since, if this object itself is a [ChildBackButtonDispatcher], [takePriority] would additionally attempt to claim priority from its parent, whereas removing the last child does not.)

### invokeCallback

```dart
Future<bool> invokeCallback(Future<bool> defaultValue)
```

override
Handles a pop route request.

This method prioritizes the children list in reverse order and calls [ChildBackButtonDispatcher.notifiedByParent] on them. If any of them handles the request (by returning a future with true), it exits this method by returning this future. Otherwise, it keeps moving on to the next child until a child handles the request. If none of the children handles the request, this back button dispatcher will then try to handle the request by itself. This back button dispatcher handles the request by notifying the router which in turn calls the [RouterDelegate.popRoute] and returns its result.

To decide whether this back button dispatcher will handle the pop route request, you can override the [RouterDelegate.popRoute] of the router delegate you pass into the router with this back button dispatcher to return a future of true or false.

### takePriority

```dart
void takePriority()
```

Make this [BackButtonDispatcher] take priority among its peers.

This has no effect when a [BackButtonDispatcher] has no parents and no children. If a [BackButtonDispatcher] does have parents or children, however, it causes this object to be the one to dispatch the notification when the parent would normally notify its callback.

The [BackButtonDispatcher] must have a listener registered before it can be told to take priority.

