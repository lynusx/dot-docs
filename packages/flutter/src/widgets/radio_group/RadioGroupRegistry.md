---
title: RadioGroupRegistry
slug: RadioGroupRegistry-class
---

An abstract interface for registering a group of radios.

Use [registerClient] or [unregisterClient] to handle registrations of radios.

The registry manages the group value for the radios. The radio needs to call [onChanged] to notify the group value needs to be changed.

## 实例属性

### groupValue
no setter
The group value for the group.

### onChanged
no setter
Notifies the registry that the a radio is selected or unselected.

## 实例方法

### registerClient

```dart
void registerClient(RadioClient<T> radio)
```

Registers a radio client.

The subclass provides additional features, such as keyboard navigation for the registered clients.

### unregisterClient

```dart
void unregisterClient(RadioClient<T> radio)
```

Unregisters a radio client.

