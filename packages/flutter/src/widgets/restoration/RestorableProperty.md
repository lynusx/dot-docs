---
title: RestorableProperty
slug: RestorableProperty-class
---

Manages an object of type `T`, whose value a [State] object wants to have restored during state restoration.

The property wraps an object of type `T`. It knows how to store its value in the restoration data and it knows how to re-instantiate that object from the information it previously stored in the restoration data.

The knowledge of how to store the wrapped object in the restoration data is encoded in the [toPrimitives] method and the knowledge of how to re-instantiate the object from that data is encoded in the [fromPrimitives] method. A call to [toPrimitives] must return a representation of the wrapped object that can be serialized with the [StandardMessageCodec]. If any collections (e.g. [List]s, [Map]s, etc.) are returned, they must not be modified after they have been returned from [toPrimitives]. At a later point in time (which may be after the application restarted), the data obtained from [toPrimitives] may be handed back to the property's [fromPrimitives] method to restore it to the previous state described by that data.

A [RestorableProperty] needs to be registered to a [RestorationMixin] using a restoration ID that is unique within the mixin. The [RestorationMixin] provides and manages the [RestorationBucket], in which the data returned by [toPrimitives] is stored.

Whenever the value returned by [toPrimitives] (or the [enabled] getter) changes, the [RestorableProperty] must call [notifyListeners]. This will trigger the [RestorationMixin] to update the data it has stored for the property in its [RestorationBucket] to the latest information returned by [toPrimitives].

When the property is registered with the [RestorationMixin], the mixin checks whether there is any restoration data available for the property. If data is available, the mixin calls [fromPrimitives] on the property, which must return an object that matches the object the property wrapped when the provided restoration data was obtained from [toPrimitives]. If no restoration data is available to restore the property's wrapped object from, the mixin calls [createDefaultValue]. The value returned by either of those methods is then handed to the property's [initWithValue] method.

Usually, subclasses of [RestorableProperty] hold on to the value provided to them in [initWithValue] and make it accessible to the [State] object that owns the property. This [RestorableProperty] base class, however, has no opinion about what to do with the value provided to [initWithValue].

The [RestorationMixin] may call [fromPrimitives]/[createDefaultValue] followed by [initWithValue] multiple times throughout the life of a [RestorableProperty]: Whenever new restoration data is made available to the [RestorationMixin] the property is registered with, the cycle of calling [fromPrimitives] (if the new restoration data contains information to restore the property from) or [createDefaultValue] (if no information for the property is available in the new restoration data) followed by a call to [initWithValue] repeats. Whenever [initWithValue] is called, the property should forget the old value it was wrapping and re-initialize itself with the newly provided value.

In a typical use case, a subclass of [RestorableProperty] is instantiated either to initialize a member variable of a [State] object or within [State.initState]. It is then registered to a [RestorationMixin] in [RestorationMixin.restoreState] and later [dispose]ed in [State.dispose]. For less common use cases (e.g. if the value stored in a [RestorableProperty] is only needed while the [State] object is in a certain state), a [RestorableProperty] may be registered with a [RestorationMixin] any time after [RestorationMixin.restoreState] has been called for the first time. A [RestorableProperty] may also be unregistered from a [RestorationMixin] before the owning [State] object is disposed by calling [RestorationMixin.unregisterFromRestoration]. This is uncommon, though, and will delete the information that the property contributed from the restoration data (meaning the value of the property will no longer be restored during a future state restoration).

See also:

- [RestorableValue], which is a [RestorableProperty] that makes the wrapped value accessible to the owning [State] object via a `value` getter and setter.
- [RestorationMixin], to which a [RestorableProperty] must be registered.
- [RestorationManager], which describes how state restoration works in Flutter.

## 构造函数

### new

```dart
RestorableProperty()
```

Creates a [RestorableProperty].

## 实例属性

### enabled
no setter
Whether the object currently returned by [toPrimitives] should be included in the restoration state.

When this returns false, no information is included in the restoration data for this property and the property will be initialized to its default value (obtained from [createDefaultValue]) the next time that restoration data is used for state restoration.

Whenever the value returned by this getter changes, [notifyListeners] must be called. When the value changes from true to false, the information last retrieved from [toPrimitives] is removed from the restoration data. When it changes from false to true, [toPrimitives] is invoked to add the latest restoration information provided by this property to the restoration data.

### isRegistered
no setter
Whether this property is currently registered with a [RestorationMixin].

### state
no setter
The [State] object that this property is registered with.

Must only be called when [isRegistered] is true.

## 实例方法

### createDefaultValue

```dart
T createDefaultValue()
```

Called by the [RestorationMixin] if no restoration data is available to restore the value of the property from to obtain the default value for the property.

The method returns the default value that the property should wrap if no restoration data is available. After this is called, [initWithValue] will be called with this method's return value.

The method may be called multiple times throughout the life of the [RestorableProperty]. Whenever new restoration data has been provided to the [RestorationMixin] the property is registered to, either this method or [fromPrimitives] is called before [initWithValue] is invoked.

### fromPrimitives

```dart
T fromPrimitives(Object? data)
```

Called by the [RestorationMixin] to convert the `data` previously retrieved from [toPrimitives] back into an object of type `T` that this property should wrap.

The object returned by this method is passed to [initWithValue] to restore the value that this property is wrapping to the value described by the provided `data`.

The method may be called multiple times throughout the life of the [RestorableProperty]. Whenever new restoration data has been provided to the [RestorationMixin] the property is registered to, either this method or [createDefaultValue] is called before [initWithValue] is invoked.

### initWithValue

```dart
void initWithValue(T value)
```

Called by the [RestorationMixin] with the `value` returned by either [createDefaultValue] or [fromPrimitives] to set the value that this property currently wraps.

The [initWithValue] method may be called multiple times throughout the life of the [RestorableProperty] whenever new restoration data has been provided to the [RestorationMixin] the property is registered to. When [initWithValue] is called, the property should forget its previous value and re-initialize itself to the newly provided `value`.

### toPrimitives

```dart
Object? toPrimitives()
```

Called by the [RestorationMixin] to retrieve the information that this property wants to store in the restoration data.

The returned object must be serializable with the [StandardMessageCodec] and if it includes any collections, those should not be modified after they have been returned by this method.

The information returned by this method may be handed back to the property in a call to [fromPrimitives] at a later point in time (possibly after the application restarted) to restore the value that the property is currently wrapping.

When the value returned by this method changes, the property must call [notifyListeners]. The [RestorationMixin] will invoke this method whenever the property's listeners are notified.

