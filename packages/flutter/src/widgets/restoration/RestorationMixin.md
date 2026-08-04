---
title: RestorationMixin
slug: RestorationMixin-mixin
---

Manages the restoration data for a [State] object of a [StatefulWidget].

Restoration data can be serialized out and, at a later point in time, be used to restore the stateful members in the [State] object to the same values they had when the data was generated.

This mixin organizes the restoration data of a [State] object in [RestorableProperty]. All the information that the [State] object wants to get restored during state restoration need to be saved in a subclass of [RestorableProperty]. For example, to restore the count value in a counter app, that value should be stored in a member variable of type [RestorableInt] instead of a plain member variable of type [int].

The mixin ensures that the current values of the [RestorableProperty]s are serialized as part of the restoration state. It is up to the [State] to ensure that the data stored in the properties is always up to date. When the widget is restored from previously generated restoration data, the values of the [RestorableProperty]s are automatically restored to the values that had when the restoration data was serialized out.

Within a [State] that uses this mixin, [RestorableProperty]s are usually instantiated to initialize member variables. Users of the mixin must override [restoreState] and register their previously instantiated [RestorableProperty]s in this method by calling [registerForRestoration]. The mixin calls this method for the first time right after [State.initState]. After registration, the values stored in the property have either been restored to their previous value or - if no restoration data for restoring is available - they are initialized with a property-specific default value. At the end of a [State] object's life cycle, all restorable properties must be disposed in [State.dispose].

In addition to being invoked right after [State.initState], [restoreState] is invoked again when new restoration data has been provided to the mixin. When this happens, the [State] object must re-register all properties with [registerForRestoration] again to restore them to their previous values as described by the new restoration data. All initialization logic that depends on the current value of a restorable property should be included in the [restoreState] method to ensure it re-executes when the properties are restored to a different value during the life time of the [State] object.

Internally, the mixin stores the restoration data from all registered properties in a [RestorationBucket] claimed from the surrounding [RestorationScope] using the [State]-provided [restorationId]. The [restorationId] must be unique in the surrounding [RestorationScope]. State restoration is disabled for the [State] object using this mixin if [restorationId] is null or when there is no surrounding [RestorationScope]. In that case, the values of the registered properties will not be restored during state restoration.

The [RestorationBucket] used to store the registered properties is available via the [bucket] getter. Interacting directly with the bucket is uncommon, but the [State] object may make this bucket available for its descendants to claim child buckets from. For that, the [bucket] is injected into the widget tree in [State.build] with the help of an [UnmanagedRestorationScope].

The [bucket] getter returns null if state restoration is turned off. If state restoration is turned on or off during the lifetime of the widget (e.g. because [restorationId] changes from null to non-null) the value returned by the getter will also change from null to non-null or vice versa. The mixin calls [didToggleBucket] on itself to notify the [State] object about this change. Overriding this method is not necessary as long as the [State] object does not directly interact with the [bucket].

Whenever the value returned by [restorationId] changes, [didUpdateRestorationId] must be called (unless the change already triggers a call to [didUpdateWidget]).

{@tool dartpad}
This example demonstrates how to make a simple counter app restorable by using the [RestorationMixin] and a [RestorableInt].

** See code in examples/api/lib/widgets/restoration/restoration_mixin.0.dart **
{@end-tool}

See also:

- [RestorableProperty], which is the base class for all restoration properties managed by this mixin.
- [RestorationManager], which describes how state restoration in Flutter works.
- [RestorationScope], which creates a new namespace for restoration IDs in the widget tree.

## 实例属性

### bucket
no setter
The [RestorationBucket] used for the restoration data of the [RestorableProperty]s registered to this mixin.

The bucket has been claimed from the surrounding [RestorationScope] using [restorationId].

The getter returns null if state restoration is turned off. When state restoration is turned on or off during the lifetime of this mixin (and hence the return value of this getter switches between null and non-null) [didToggleBucket] is called.

Interacting directly with this bucket is uncommon. However, the bucket may be injected into the widget tree in the [State]'s `build` method using an [UnmanagedRestorationScope]. That allows descendants to claim child buckets from this bucket for their own restoration needs.

### restorationId
no setter
The restoration ID used for the [RestorationBucket] in which the mixin will store the restoration data of all registered properties.

The restoration ID is used to claim a child [RestorationScope] from the surrounding [RestorationScope] (accessed via [RestorationScope.of]) and the ID must be unique in that scope (otherwise an exception is triggered in debug mode).

State restoration for this mixin is turned off when this getter returns null or when there is no surrounding [RestorationScope] available. When state restoration is turned off, the values of the registered properties cannot be restored.

Whenever the value returned by this getter changes, [didUpdateRestorationId] must be called unless the (unless the change already triggered a call to [didUpdateWidget]).

The restoration ID returned by this getter is often provided in the constructor of the [StatefulWidget] that this [State] object is associated with.

### restorePending
no setter
Whether [restoreState] will be called at the beginning of the next build phase.

Returns true when new restoration data has been provided to the mixin, but the registered [RestorableProperty]s have not been restored to their new values (as described by the new restoration data) yet. The properties will get the values restored when [restoreState] is invoked at the beginning of the next build cycle.

While this is true, [bucket] will also still return the old bucket with the old restoration data. It will update to the new bucket with the new data just before [restoreState] is invoked.

## 实例方法

### didToggleBucket

```dart
void didToggleBucket(RestorationBucket? oldBucket)
```

Called when [bucket] switches between null and non-null values.

[State] objects that wish to directly interact with the bucket may override this method to store additional values in the bucket when one becomes available or to save values stored in a bucket elsewhere when the bucket goes away. This is uncommon and storing those values in [RestorableProperty]s should be considered instead.

The `oldBucket` is provided to the method when the [bucket] getter changes from non-null to null. The `oldBucket` argument is null when the [bucket] changes from null to non-null.

See also:

- [restoreState], which is called when the [bucket] changes from one non-null value to another non-null value.

### didUpdateRestorationId

```dart
void didUpdateRestorationId()
```

Must be called when the value returned by [restorationId] changes.

This method is automatically called from [didUpdateWidget]. Therefore, manually invoking this method may be omitted when the change in [restorationId] was caused by an updated widget.

### registerForRestoration

```dart
void registerForRestoration(
  RestorableProperty<Object?> property,
  String restorationId,
)
```

Registers a [RestorableProperty] for state restoration.

The registration associates the provided `property` with the provided `restorationId`. If restoration data is available for the provided `restorationId`, the property's value is restored to the value described by the restoration data. If no restoration data is available, the property will be initialized to a property-specific default value.

Each property within a [State] object must be registered under a unique ID. Only registered properties will have their values restored during state restoration.

Typically, this method is called from within [restoreState] to register all restorable properties of the owning [State] object. However, if a given [RestorableProperty] is only needed when certain conditions are met within the [State], [registerForRestoration] may also be called at any time after [restoreState] has been invoked for the first time.

A property that has been registered outside of [restoreState] must be re-registered within [restoreState] the next time that method is called unless it has been unregistered with [unregisterFromRestoration].

### restoreState

```dart
void restoreState(RestorationBucket? oldBucket, bool initialRestore)
```

Called to initialize or restore the [RestorableProperty]s used by the [State] object.

This method is always invoked at least once right after [State.initState] to register the [RestorableProperty]s with the mixin even when state restoration is turned off or no restoration data is available for this [State] object.

Typically, [registerForRestoration] is called from this method to register all [RestorableProperty]s used by the [State] object with the mixin. The registration will either restore the property's value to the value described by the restoration data, if available, or, if no restoration data is available - initialize it to a property-specific default value.

The method is called again whenever new restoration data (in the form of a new [bucket]) has been provided to the mixin. When that happens, the [State] object must re-register all previously registered properties, which will restore their values to the value described by the new restoration data.

Since the method may change the value of the registered properties when new restoration state is provided, all initialization logic that depends on a specific value of a [RestorableProperty] should be included in this method. That way, that logic re-executes when the [RestorableProperty]s have their values restored from newly provided restoration data.

The first time the method is invoked, the provided `oldBucket` argument is always null. In subsequent calls triggered by new restoration data in the form of a new bucket, the argument given is the previous value of [bucket].

### unregisterFromRestoration

```dart
void unregisterFromRestoration(RestorableProperty<Object?> property)
```

Unregisters a [RestorableProperty] from state restoration.

The value of the `property` is removed from the restoration data and it will not be restored if that data is used in a future state restoration.

Calling this method is uncommon, but may be necessary if the data of a [RestorableProperty] is only relevant when the [State] object is in a certain state. When the data of a property is no longer necessary to restore the internal state of a [State] object, it may be removed from the restoration data by calling this method.

