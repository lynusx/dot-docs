---
title: RestorableListenable
slug: RestorableListenable-class
---

A base class for creating a [RestorableProperty] that stores and restores a [Listenable].

This class may be used to implement a [RestorableProperty] for a [Listenable], whose information it needs to store in the restoration data change whenever the [Listenable] notifies its listeners.

The [RestorationMixin] this property is registered with will call [toPrimitives] whenever the wrapped [Listenable] notifies its listeners to update the information that this property has stored in the restoration data.

## 实例属性

### value
no setter
The [Listenable] stored in this property.

A representation of the current value of the [Listenable] is stored in the restoration data. During state restoration, the [Listenable] returned by this getter will be restored to the state it had when the restoration data the property is getting restored from was collected.

The [value] can only be accessed after the property has been registered with a [RestorationMixin] by calling [RestorationMixin.registerForRestoration].

