---
title: NativeCallable
slug: NativeCallable-class
---

用于监听原生函数调用的可原生调用对象（native callable）。

创建一个链接到 Dart 函数的原生函数，使得调用该原生函数时，会以某种方式调用该 Dart 函数，并将参数转换为 Dart 值。

## 构造函数

### isolateGroupBound

```dart
NativeCallable.isolateGroupBound(
  @DartRepresentationOf("T") Function callback, {
  Object? exceptionalReturn,
})
```

构造一个可从任意线程调用的 [NativeCallable]。

当原生代码调用函数 [nativeFunction] 时，[callback] 会在最初构造该 callable 的 [Isolate] 所属的 Isolate 组内执行。具体而言，这意味着如果尝试访问某个未在组内 Isolate 间共享的静态或全局字段，将导致 [Error]。

如果 [callback] 抛出异常，该原生函数会返回 `exceptionalReturn`，其类型必须可赋值给 [callback] 的返回类型。

[callback] 和 `exceptionalReturn` 必须是**可平凡共享的**（trivially shareable）。

不再需要此回调时，必须调用 [close] 将其关闭。

调用 [NativeCallable.close] 之后，从原生代码调用 [nativeFunction] 将导致未定义行为。

注意：这是一项实验性功能，未来可能发生变化。

### isolateLocal

```dart
NativeCallable.isolateLocal(
  @DartRepresentationOf("T") Function callback, {
  Object? exceptionalReturn,
})
```

构造一个必须在创建它的同一线程上调用的 [NativeCallable]。

如果 [callback] 抛出异常，该原生函数会返回 `exceptionalReturn`，其类型必须可赋值给 [callback] 的返回类型。

返回的函数地址只能在当前 Isolate 的 mutator（主）线程上调用，如果在其他任何线程上调用，将导致进程中止。要创建可从任意线程调用的回调，请使用 [NativeCallable.listener]。

与 [Pointer.fromFunction] 不同，[NativeCallable] 可以由任意 Dart 函数或闭包构造，不局限于静态函数或顶层函数。

不再需要此回调时，必须调用 [close] 将其关闭。创建该回调的 [Isolate] 会一直保持存活，直到调用 [close] 为止。调用 [NativeCallable.close] 之后，从原生代码调用 [nativeFunction] 将导致未定义行为。

### listener

```dart
NativeCallable.listener(@DartRepresentationOf("T") Function callback)
```

构造一个可从任意线程调用的 [NativeCallable]。

当原生代码调用函数 [nativeFunction] 时，参数会通过 [SendPort] 发送给创建该 [NativeCallable] 的 [Isolate]，随后调用该回调。

原生代码不会等待回调的响应，因此仅支持返回值为 void 的函数。

该回调会在未来某个时刻被调用，原生调用方不能假定回调会立即执行。传给回调的资源（例如指向 malloc 分配内存的指针，或输出参数）在调用完成之前必须保持有效。

不再需要此回调时，必须调用 [close] 将其关闭。创建该回调的 [Isolate] 会一直保持存活，直到调用 [close] 为止。调用 [NativeCallable.close] 之后，从原生代码调用 [nativeFunction] 将导致未定义行为。

例如：

```dart
import 'dart:async';
import 'dart:ffi';
import 'package:ffi/ffi.dart';

// 使用一个在后台线程处理请求的原生 HTTP 库，来处理一次简单的 HTTP GET 请求。
Future<String> httpGet(String uri) async {
  final uriPointer = uri.toNativeUtf8();

  // 创建 NativeCallable.listener。
  final completer = Completer<String>();
  late final NativeCallable<NativeHttpCallback> callback;
  void onResponse(Pointer<Utf8> responsePointer) {
    completer.complete(responsePointer.toDartString());
    calloc.free(responsePointer);
    calloc.free(uriPointer);

    // 记得在原生 API 使用完 NativeCallable 后将其关闭，
    // 否则该 isolate 将无限期保持存活。
    callback.close();
  }
  callback = NativeCallable<NativeHttpCallback>.listener(onResponse);

  // 调用原生 HTTP API。本示例中的 HTTP 库会在后台线程处理我们的请求，
  // 并在收到响应时在同一线程上调用该回调。
  nativeHttpGet(uriPointer, callback.nativeFunction);

  return completer.future;
}

// 从 DynamicLibrary 加载原生函数。
final DynamicLibrary dylib = DynamicLibrary.process();
typedef NativeHttpCallback = Void Function(Pointer<Utf8>);

typedef HttpGetFunction = void Function(
    Pointer<Utf8>, Pointer<NativeFunction<NativeHttpCallback>>);
typedef HttpGetNativeFunction = Void Function(
    Pointer<Utf8>, Pointer<NativeFunction<NativeHttpCallback>>);
final nativeHttpGet =
    dylib.lookupFunction<HttpGetNativeFunction, HttpGetFunction>(
        'http_get');
```

## 实例属性

### keepIsolateAlive

无设置器
此 [NativeCallable] 是否让其 [Isolate] 保持存活。

默认情况下，[NativeCallable] 会让创建它的 [Isolate] 一直保持存活，直到调用 [close] 为止。如果将 [keepIsolateAlive] 设为 `false`，即使 [NativeCallable] 未被关闭，该 isolate 也可能退出。

注意：IsolateGroupBound 类型的回调不与任何 [Isolate] 关联，因此不会让某个 isolate 保持存活。尝试将 [keepIsolateAlive] 设为 true 会抛出异常。

### nativeFunction

无设置器
用于调用传给构造函数的 `callback` 的原生函数指针。

该 callable 被 [close] 之后，不得再读取此指针。

## 实例方法

### close

```dart
void close()
```

关闭此回调并释放其资源。

之后再调用已有的 [nativeFunction] 将导致未定义行为。

后续对 [close] 的调用会被忽略。

在 [callback] 内部调用 [close] 是安全的。
