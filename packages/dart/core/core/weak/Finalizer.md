---
title: Finalizer
slug: Finalizer-class
---

A finalizer which can be attached to Dart objects.

A finalizer can create attachments between the finalizer and any number of Dart values, by calling [attach] with the value, along with a _finalization token_ and an optional _attach key_, which are part of the attachment.

When a Dart value becomes inaccessible to the program, any finalizer that currently has an attachment to the value *may* have its callback function called with the attachment's finalization token.

Example:
```dart
class Database {
  // Keeps the finalizer itself reachable, otherwise it might be disposed
  // before the finalizer callback gets a chance to run.
  static final Finalizer<DBConnection> _finalizer =
      Finalizer((connection) => connection.close());

  final DBConnection _connection;

  Database._fromConnection(this._connection);

  factory Database.connect() {
    // Wraps the connection in a nice user API,
    // *and* closes connection if the user forgets to.
    final connection = DBConnection.connect();
    final wrapper = Database._fromConnection(connection);
    // Calls finalizer callback when `wrapper` is no longer reachable.
    _finalizer.attach(wrapper, connection, detach: wrapper);
    return wrapper;
  }

  void close() {
    // User requested close.
    _connection.close();
    // Detach from finalizer, no longer needed.
    _finalizer.detach(this);
  }

  // Some useful methods.
}
```
This example has an example of an external resource that needs clean-up. The finalizer is used to clean up an external connection when the user of the API no longer has access to that connection. The example uses the same object as attached object and detach key, which is a useful approach when each attached object can be detached individually. Being a detachment key doesn't keep an object alive.

No promises are made that the callback will ever be called. The only thing that is guaranteed is that if a finalizer's callback is called with a specific finalization token as argument, then at least one value with an attachment to the finalizer that has that finalization token, is no longer accessible to the program.

If the finalizer *itself* becomes unreachable, it's allowed to be garbage collected and then it won't trigger any further callbacks. Always make sure to keep the finalizer itself reachable while it's needed.

If multiple finalizers are attached to a single object, or the same finalizer is attached multiple times to an object, and that object becomes inaccessible to the program, then any number (including zero) of those attachments may trigger their associated finalizer's callback. It will not necessarily be all or none of them.

Finalization callbacks will happen as *events*. They will not happen during execution of other code, and not as a microtask, but as high-level events similar to timer events.

Finalization callbacks must not throw.

When running on the Dart native runtime, and the callback is a native function rather than a Dart function, use `dart:ffi`'s [NativeFinalizer] instead.

## 构造函数

### new

```dart
Finalizer(void Function(T) callback)
```

Creates a finalizer with the given finalization callback.

The [callback] is bound to the current zone when the [Finalizer] is created, and will run in that zone when called.

## 实例方法

### attach

```dart
void attach(Object value, T finalizationToken, {Object? detach})
```

Attaches this finalizer to [value].

When [value] is no longer accessible to the program, while still having an attachment to this finalizer, the callback of this finalizer *may* be called with [finalizationToken] as argument. The callback may be called at most once per active attachment, ones which have not been detached by calling [Finalizer.detach].

The [detach] value is only used by the finalizer to identify the current attachment. If a non-`null` [detach] value is provided, the same (identical) value can be passed to [Finalizer.detach] to remove the attachment. If no (non-`null`) value is provided, the attachment cannot be removed again.

The [value] and [detach] arguments do not count towards those objects being accessible to the program. Both must be objects supported as an [Expando] key. They may be the *same* object.

Example:
```dart
class Database {
  // Keeps the finalizer itself reachable, otherwise it might be disposed
  // before the finalizer callback gets a chance to run.
  static final Finalizer<DBConnection> _finalizer =
      Finalizer((connection) => connection.close());

  factory Database.connect() {
    // Wraps the connection in a nice user API,
    // *and* closes connection if the user forgets to.
    final connection = DBConnection.connect();
    final wrapper = Database._fromConnection();
    // Calls finalizer callback when `wrapper` is no longer reachable.
    _finalizer.attach(wrapper, connection, detach: wrapper);
    return wrapper;
  }

  Database._fromConnection();

  // Some useful methods.
}
```

Multiple objects may be attached using the same finalization token, and the finalizer can be attached multiple times to the same object with different, or the same, finalization token.

### detach

```dart
void detach(Object detach)
```

Detaches this finalizer from values attached with [detach].

Each attachment between this finalizer and a value, which was created by calling [attach] with the [detach] object as `detach` argument, is removed.

If the finalizer was attached multiple times to the same value with different detachment keys, only those attachments which used [detach] are removed.

After detaching, an attachment won't cause any callbacks to happen if the object become inaccessible.

Example:
```dart
class Database {
  // Keeps the finalizer itself reachable, otherwise it might be disposed
  // before the finalizer callback gets a chance to run.
  static final Finalizer<DBConnection> _finalizer =
      Finalizer((connection) => connection.close());

  final DBConnection _connection;

  Database._fromConnection(this._connection);

  void close() {
    // User requested close.
    _connection.close();
    // Detach from finalizer, no longer needed.
    // Was attached using this object as `detach` token.
    _finalizer.detach(this);
  }

  // Some useful methods.
}
```

