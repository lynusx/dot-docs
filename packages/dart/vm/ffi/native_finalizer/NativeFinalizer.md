---
title: NativeFinalizer
slug: NativeFinalizer-class
---

A native finalizer which can be attached to Dart objects.

When [attach]ed to a Dart object, this finalizer's native callback is called after the Dart object is garbage collected or becomes inaccessible for other reasons.

Callbacks will happen as early as possible, when the object becomes inaccessible to the program, and may happen at any moment during execution of the program. At the latest, when an isolate group shuts down, this callback is guaranteed to be called for each object in that isolate group that the finalizer is still attached to.

Compared to the [Finalizer] from `dart:core`, which makes no promises to ever call an attached callback, this native finalizer promises that all attached finalizers are definitely called at least once before the isolate group shuts down, and the callbacks are called as soon as possible after an object is recognized as inaccessible.

Note that an isolate group is not necessarily guaranteed to shutdown normally as the whole process might crash or be abruptly terminated by a function like `exit`. This means `NativeFinalizer` can not be relied upon for running actions on the programs exit.

When the callback is a Dart function rather than a native function, use [Finalizer] instead.

A native finalizer can be used to close native resources. See the following example.

```dart
/// [Database] enables interacting with the native database.
///
/// After [close] is called, cannot be used to [query].
///
/// If a [Database] is garbage collected, it is automatically closed by
/// means of a native finalizer. Prefer closing manually for timely
/// release of native resources.
///
/// Note this class is incomplete and for illustration purposes only.
class Database implements Finalizable {
  /// The native finalizer runs [_closeDatabasePointer] on [_nativeDatabase]
  /// if the object is garbage collected.
  ///
  /// Keeps the finalizer itself reachable, otherwise it might be disposed
  /// before the finalizer callback gets a chance to run.
  static final _finalizer =
      NativeFinalizer(_nativeDatabaseBindings.closeDatabaseAddress.cast());

  /// The native resource.
  ///
  /// Should be closed exactly once with [_closeDatabase] or
  /// [_closeDatabasePointer].
  Pointer<_NativeDatabase> _nativeDatabase;

  /// Used to prevent double close and usage after close.
  bool _closed = false;

  Database._(this._nativeDatabase);

  /// Open a database.
  factory Database.open() {
    final nativeDatabase = _nativeDatabaseBindings.openDatabase();
    final database = Database._(nativeDatabase);
    _finalizer.attach(database, nativeDatabase.cast(), detach: database);
    return database;
  }

  /// Closes this database.
  ///
  /// This database cannot be used anymore after it is closed.
  void close() {
    if (_closed) {
      return;
    }
    _closed = true;
    _finalizer.detach(this);
    _nativeDatabaseBindings.closeDatabase(_nativeDatabase);
  }

  /// Query the database.
  ///
  /// The database should not have been closed.
  void query() {
    if (_closed) {
      throw StateError('The database has been closed.');
    }

    // Query the database.
  }
}

final _nativeDatabaseBindings = _NativeDatabaseLib(DynamicLibrary.process());

// The following classes are typically generated with `package:ffigen`.
// Use `symbol-address` to expose the address of the close function.
class _NativeDatabaseLib {
  final DynamicLibrary _library;

  _NativeDatabaseLib(this._library);

  late final openDatabase = _library.lookupFunction<
      Pointer<_NativeDatabase> Function(),
      Pointer<_NativeDatabase> Function()>('OpenDatabase');
  late final closeDatabaseAddress =
      _library.lookup<NativeFunction<Void Function(Pointer<_NativeDatabase>)>>(
          'CloseDatabase');
  late final closeDatabase = closeDatabaseAddress
      .asFunction<void Function(Pointer<_NativeDatabase>)>();
}

final class _NativeDatabase extends Opaque {}
```

## 构造函数

### new

```dart
NativeFinalizer(Pointer<NativeFinalizerFunction> callback)
```

Creates a finalizer with the given finalization callback.

The [callback] must be a native function which can be executed outside of a Dart isolate. This also means that passing an FFI trampoline (a function a function pointer obtained via [Pointer.fromFunction]) is not supported.

The callback is not allowed to re-enter the Dart VM via Dart C APIs, with two exceptions: it is allowed to call `Dart_DeletePersistentHandle` and `Dart_DeleteWeakPersistentHandle`. Calling any other Dart C API function results in undefined behavior, which means it can cause anything from crashes and deadlocks to silent memory corruptions.

The [callback] might be invoked on an arbitrary thread. It will have a current isolate group but will not have a current isolate.

## 实例方法

### attach

```dart
void attach(
  Finalizable value,
  Pointer<Void> token, {
  Object? detach,
  int? externalSize,
})
```

Attaches this finalizer to [value].

When [value] is no longer accessible to the program, the finalizer will call its callback function with [token] as argument.

If a non-`null` [detach] value is provided, that object can be passed to [Finalizer.detach] to remove the attachment again.

The [value] and [detach] arguments do not count towards those objects being accessible to the program. Both must be objects supported as an [Expando] key. They may be the *same* object.

Multiple objects may be using the same finalization token, and the finalizer can be attached multiple times to the same object with different, or the same, finalization token.

The callback will be called exactly once per attachment, except for registrations which have been detached since they were attached.

The [externalSize] should represent the amount of native (non-Dart) memory owned by the given [value]. This information is used for garbage collection scheduling heuristics.

### detach

```dart
void detach(Object detach)
```

Detaches this finalizer from values attached with [detach].

If this finalizer was attached multiple times to the same object with different detachment keys, only those attachments which used [detach] are removed.

After detaching, an attachment won't cause any callbacks to happen if the object become inaccessible.

