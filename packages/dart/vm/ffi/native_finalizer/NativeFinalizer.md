---
title: NativeFinalizer
slug: NativeFinalizer-class
---

可附加到 Dart 对象上的原生终结器（native finalizer）。

当 [attach] 到某个 Dart 对象后，一旦该 Dart 对象被垃圾回收或因其他原因变得不可访问，此终结器的原生回调就会被调用。

回调会在该对象对程序变得不可访问后尽早触发，且可能在程序执行期间的任意时刻发生。最迟在 Isolate 组关闭时，会保证针对该组内所有仍附加了此终结器的对象各调用一次此回调。

相比 `dart:core` 中的 [Finalizer]（它不保证一定会调用已附加的回调），此原生终结器承诺：所有已附加的终结器都会在 Isolate 组关闭之前至少被调用一次，并且在某个对象被识别为不可访问后会尽快调用回调。

请注意，Isolate 组并不一定保证能正常关闭，因为整个进程可能崩溃，或被诸如 `exit` 之类的函数骤然终止。这意味着不能依赖 `NativeFinalizer` 来在程序退出时执行操作。

当回调是 Dart 函数而非原生函数时，请改用 [Finalizer]。

原生终结器可用于关闭原生资源，参见以下示例。

```dart
/// [Database] 用于与原生数据库交互。
///
/// 调用 [close] 之后，不能再用于 [query]。
///
/// 如果 [Database] 被垃圾回收，会通过原生终结器自动关闭。
/// 为了及时释放原生资源，建议手动关闭。
///
/// 注意此类并不完整，仅用于示例说明。
class Database implements Finalizable {
  /// 如果该对象被垃圾回收，原生终结器会对 [_nativeDatabase]
  /// 运行 [_closeDatabasePointer]。
  ///
  /// 保持终结器本身可达，否则它可能在终结器回调有机会运行之前
  /// 就被释放。
  static final _finalizer =
      NativeFinalizer(_nativeDatabaseBindings.closeDatabaseAddress.cast());

  /// 原生资源。
  ///
  /// 应通过 [_closeDatabase] 或 [_closeDatabasePointer]
  /// 恰好关闭一次。
  Pointer<_NativeDatabase> _nativeDatabase;

  /// 用于防止重复关闭以及关闭后再次使用。
  bool _closed = false;

  Database._(this._nativeDatabase);

  /// 打开一个数据库。
  factory Database.open() {
    final nativeDatabase = _nativeDatabaseBindings.openDatabase();
    final database = Database._(nativeDatabase);
    _finalizer.attach(database, nativeDatabase.cast(), detach: database);
    return database;
  }

  /// 关闭此数据库。
  ///
  /// 关闭后此数据库不能再使用。
  void close() {
    if (_closed) {
      return;
    }
    _closed = true;
    _finalizer.detach(this);
    _nativeDatabaseBindings.closeDatabase(_nativeDatabase);
  }

  /// 查询该数据库。
  ///
  /// 该数据库不应处于已关闭状态。
  void query() {
    if (_closed) {
      throw StateError('The database has been closed.');
    }

    // 查询数据库。
  }
}

final _nativeDatabaseBindings = _NativeDatabaseLib(DynamicLibrary.process());

// 以下类通常由 `package:ffigen` 生成。
// 使用 `symbol-address` 暴露 close 函数的地址。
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

使用给定的终结回调创建一个终结器。

[callback] 必须是可以在 Dart Isolate 之外执行的原生函数。这也意味着不支持传入 FFI trampoline（即通过 [Pointer.fromFunction] 获得的函数指针）。

该回调不允许通过 Dart C API 重新进入 Dart VM，但有两个例外：允许调用 `Dart_DeletePersistentHandle` 和 `Dart_DeleteWeakPersistentHandle`。调用任何其他 Dart C API 函数都会导致未定义行为，可能引发从崩溃、死锁到静默内存损坏等各种问题。

[callback] 可能在任意线程上被调用，它会拥有一个当前 Isolate 组，但不会拥有当前 Isolate。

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

将此终结器附加到 [value] 上。

当 [value] 不再对程序可访问时，该终结器会以 [token] 为参数调用其回调函数。

如果提供了非 `null` 的 [detach] 值，可以将该对象传给 [Finalizer.detach] 来重新移除此次附加。

[value] 和 [detach] 参数不计入这些对象对程序的可访问性判断。二者都必须是支持作为 [Expando] 键的对象，它们可以是**同一个**对象。

多个对象可以使用同一个终结令牌，并且同一个对象也可以使用不同的（或相同的）终结令牌多次附加此终结器。

每次附加，回调都会被恰好调用一次，但如果某次注册在被调用前就已被解除附加，则不会调用。

[externalSize] 应表示给定 [value] 所拥有的原生（非 Dart）内存量，该信息用于垃圾回收调度的启发式判断。

### detach

```dart
void detach(Object detach)
```

将此终结器从使用 [detach] 附加的值上解除。

如果此终结器曾以不同的解除附加键多次附加到同一个对象上，则只会移除使用 [detach] 的那些附加。

解除附加后，即使该对象变得不可访问，此次附加也不会再触发任何回调。
