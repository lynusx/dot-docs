---
title: Finalizer
slug: Finalizer-class
---

可附加到 Dart 对象上的终结器（finalizer）。

终结器可以在自身与任意数量的 Dart 值之间建立关联：调用 [attach] 并传入该值、一个*终结令牌（finalization token）*，以及一个可选的*附加键（attach key）*，这些共同构成一次关联。

当某个 Dart 值对程序变得不可访问时，当前与该值存在关联的任何终结器，都*可能*会以该关联的终结令牌为参数调用其回调函数。

示例：

```dart
class Database {
  // 保持终结器本身可达，否则它可能在终结器回调有机会运行之前就被回收。
  static final Finalizer<DBConnection> _finalizer =
      Finalizer((connection) => connection.close());

  final DBConnection _connection;

  Database._fromConnection(this._connection);

  factory Database.connect() {
    // 将连接封装成一个友好的用户 API，
    // *并且*在用户忘记关闭连接时自动关闭它。
    final connection = DBConnection.connect();
    final wrapper = Database._fromConnection(connection);
    // 当 `wrapper` 不再可达时调用终结器回调。
    _finalizer.attach(wrapper, connection, detach: wrapper);
    return wrapper;
  }

  void close() {
    // 用户主动请求关闭。
    _connection.close();
    // 从终结器中分离，不再需要。
    _finalizer.detach(this);
  }

  // 一些有用的方法。
}
```

这个示例展示了一个需要清理的外部资源。当 API 的使用者不再能访问某个外部连接时，终结器就用来清理该连接。示例中将同一个对象同时用作附加对象和分离键，当每个附加对象都能单独分离时，这是一种很有用的做法。作为分离键并不会使对象保持存活。

无法保证回调一定会被调用。唯一能保证的是：如果终结器的回调以某个特定的终结令牌为参数被调用，那么至少有一个曾以该终结令牌与该终结器建立关联的值，已经对程序不可访问。

如果终结器*本身*变得不可达，它可以被垃圾回收，此后就不会再触发任何回调。因此，务必在终结器仍被需要时保持其本身可达。

如果多个终结器附加到同一个对象上，或者同一个终结器多次附加到同一个对象上，而该对象随后对程序变得不可访问，那么这些关联中的任意数量（包括零个）都可能触发各自关联的终结器回调，不一定是全部触发或全部不触发。

终结回调会以*事件*的形式发生，不会在其他代码执行期间发生，也不会作为微任务（microtask）发生，而是作为类似定时器事件的高层事件发生。

终结回调不能抛出异常。

在 Dart 原生运行时上运行，且回调是原生函数而非 Dart 函数时，应改用 `dart:ffi` 提供的 [NativeFinalizer]。

## 构造函数

### new

```dart
Finalizer(void Function(T) callback)
```

使用给定的终结回调创建一个终结器。

[Finalizer] 创建时，[callback] 会绑定到当前 zone，调用时将在该 zone 中运行。

## 实例方法

### attach

```dart
void attach(Object value, T finalizationToken, {Object? detach})
```

将此终结器附加到 [value] 上。

当 [value] 对程序不再可访问、但仍与此终结器存在关联时，此终结器的回调*可能*会以 [finalizationToken] 为参数被调用。每个未通过调用 [Finalizer.detach] 分离的活跃关联，其回调至多被调用一次。

[detach] 值仅供终结器用于标识当前关联。如果提供了非 `null` 的 [detach] 值，则可以将相同（同一个）的值传给 [Finalizer.detach] 以移除该关联；如果未提供（非 `null` 的）值，则该关联将无法再被移除。

[value] 和 [detach] 参数本身不会使这些对象对程序保持可访问。二者都必须是支持作为 [Expando] 键的对象，且二者可以是*同一个*对象。

示例：

```dart
class Database {
  // 保持终结器本身可达，否则它可能在终结器回调有机会运行之前就被回收。
  static final Finalizer<DBConnection> _finalizer =
      Finalizer((connection) => connection.close());

  factory Database.connect() {
    // 将连接封装成一个友好的用户 API，
    // *并且*在用户忘记关闭连接时自动关闭它。
    final connection = DBConnection.connect();
    final wrapper = Database._fromConnection();
    // 当 `wrapper` 不再可达时调用终结器回调。
    _finalizer.attach(wrapper, connection, detach: wrapper);
    return wrapper;
  }

  Database._fromConnection();

  // 一些有用的方法。
}
```

多个对象可以使用相同的终结令牌进行附加，同一个终结器也可以用不同的（或相同的）终结令牌多次附加到同一个对象上。

### detach

```dart
void detach(Object detach)
```

将此终结器从使用 [detach] 附加的值上分离。

此终结器与某个值之间的每一次关联——即通过调用 [attach] 并以 [detach] 对象作为 `detach` 参数所创建的关联——都会被移除。

如果该终结器曾使用不同的分离键多次附加到同一个值上，则只会移除使用 [detach] 建立的那些关联。

分离后，即便对象变得不可访问，该关联也不会再引发任何回调。

示例：

```dart
class Database {
  // 保持终结器本身可达，否则它可能在终结器回调有机会运行之前就被回收。
  static final Finalizer<DBConnection> _finalizer =
      Finalizer((connection) => connection.close());

  final DBConnection _connection;

  Database._fromConnection(this._connection);

  void close() {
    // 用户主动请求关闭。
    _connection.close();
    // 从终结器中分离，不再需要。
    // 之前是以该对象作为 `detach` 令牌进行附加的。
    _finalizer.detach(this);
  }

  // 一些有用的方法。
}
```
