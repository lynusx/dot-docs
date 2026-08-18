---
title: NativeCallable
slug: NativeCallable-class
---

A native callable which listens for calls to a native function.

Creates a native function linked to a Dart function, so that calling the native function will call the Dart function in some way, with the arguments converted to Dart values.

## 构造函数

### isolateGroupBound

```dart
NativeCallable.isolateGroupBound(
  @DartRepresentationOf("T") Function callback, {
  Object? exceptionalReturn,
})
```

Constructs a [NativeCallable] that can be invoked from any thread.

When the native code invokes the function [nativeFunction], the [callback] will be executed within the isolate group of the [Isolate] which originally constructed the callable. Specifically, this means that an attempt to access any static or global field which is not shared between isolates in a group will result in a [Error].

If an exception is thrown by the [callback], the native function will return the `exceptionalReturn`, which must be assignable to the return type of the [callback].

[callback] and [exceptionalReturn] must be _trivially shareable_.

This callback must be [close]d when it is no longer needed.

After [NativeCallable.close] is called, invoking the [nativeFunction] from native code will cause undefined behavior.

NOTE: This is an experimental feature and may change in the future.

### isolateLocal

```dart
NativeCallable.isolateLocal(
  @DartRepresentationOf("T") Function callback, {
  Object? exceptionalReturn,
})
```

Constructs a [NativeCallable] that must be invoked from the same thread that created it.

If an exception is thrown by the [callback], the native function will return the `exceptionalReturn`, which must be assignable to the return type of the [callback].

The returned function address can only be invoked on the mutator (main) thread of the current isolate. It will abort the process if invoked on any other thread. Use [NativeCallable.listener] to create callbacks that can be invoked from any thread.

Unlike [Pointer.fromFunction], [NativeCallable]s can be constructed from any Dart function or closure, not just static or top level functions.

This callback must be [close]d when it is no longer needed. The [Isolate] that created the callback will be kept alive until [close] is called. After [NativeCallable.close] is called, invoking the [nativeFunction] from native code will cause undefined behavior.

### listener

```dart
NativeCallable.listener(@DartRepresentationOf("T") Function callback)
```

Constructs a [NativeCallable] that can be invoked from any thread.

When the native code invokes the function [nativeFunction], the arguments will be sent over a [SendPort] to the [Isolate] that created the [NativeCallable], and the callback will be invoked.

The native code does not wait for a response from the callback, so only functions returning void are supported.

The callback will be invoked at some time in the future. The native caller cannot assume the callback will be run immediately. Resources passed to the callback (such as pointers to malloc'd memory, or output parameters) must be valid until the call completes.

This callback must be [close]d when it is no longer needed. The [Isolate] that created the callback will be kept alive until [close] is called. After [NativeCallable.close] is called, invoking the [nativeFunction] from native code will cause undefined behavior.

For example:

```dart
import 'dart:async';
import 'dart:ffi';
import 'package:ffi/ffi.dart';

// Processes a simple HTTP GET request using a native HTTP library that
// processes the request on a background thread.
Future<String> httpGet(String uri) async {
  final uriPointer = uri.toNativeUtf8();

  // Create the NativeCallable.listener.
  final completer = Completer<String>();
  late final NativeCallable<NativeHttpCallback> callback;
  void onResponse(Pointer<Utf8> responsePointer) {
    completer.complete(responsePointer.toDartString());
    calloc.free(responsePointer);
    calloc.free(uriPointer);

    // Remember to close the NativeCallable once the native API is
    // finished with it, otherwise this isolate will stay alive
    // indefinitely.
    callback.close();
  }
  callback = NativeCallable<NativeHttpCallback>.listener(onResponse);

  // Invoke the native HTTP API. Our example HTTP library processes our
  // request on a background thread, and calls the callback on that same
  // thread when it receives the response.
  nativeHttpGet(uriPointer, callback.nativeFunction);

  return completer.future;
}

// Load the native functions from a DynamicLibrary.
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

no setter
Whether this [NativeCallable] keeps its [Isolate] alive.

By default, [NativeCallable]s keep the [Isolate] that created them alive until [close] is called. If [keepIsolateAlive] is set to `false`, the isolate may exit even if the [NativeCallable] isn't closed.

Note: IsolateGroupBound-callbacks are not associated with an [Isolate], so won't keep an isolate alive. Attempts to set [keepIsolateAlive] to true, will throw.

### nativeFunction

no setter
The native function pointer which can be used to invoke the `callback` passed to the constructor.

This pointer must not be read after the callable has been [close]d.

## 实例方法

### close

```dart
void close()
```

Closes this callback and releases its resources.

Further calls to existing [nativeFunction]s will result in undefined behavior.

Subsequent calls to [close] will be ignored.

It is safe to call [close] inside the [callback].
