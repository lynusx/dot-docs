---
title: Isolate
slug: Isolate-class
---

An isolated Dart execution context.

All Dart code runs in an isolate, and code can access classes and values only from the same isolate. Different isolates can communicate by sending values through ports (see [ReceivePort], [SendPort]).

An `Isolate` object is a reference to an isolate, usually different from the current isolate. It represents, and can be used to control, the other isolate.

When spawning a new isolate, the spawning isolate receives an `Isolate` object representing the new isolate when the spawn operation succeeds.

Isolates run code in its own event loop, and each event may run smaller tasks in a nested microtask queue.

An `Isolate` object allows other isolates to control the event loop of the isolate that it represents, and to inspect the isolate, for example by pausing the isolate or by getting events when the isolate has an uncaught error.

The [controlPort] identifies and gives access to controlling the isolate, and the [pauseCapability] and [terminateCapability] guard access to some control operations. For example, calling [pause] on an `Isolate` object created without a [pauseCapability], has no effect.

The `Isolate` object provided by a spawn operation will have the control port and capabilities needed to control the isolate. New isolate objects can be created without some of these capabilities if necessary, using the [Isolate.new] constructor.

An `Isolate` object cannot be sent over a `SendPort`, but the control port and capabilities can be sent, and can be used to create a new functioning `Isolate` object in the receiving port's isolate.

## 构造函数

### new

```dart
Isolate(
  SendPort controlPort, {
  Capability? pauseCapability,
  Capability? terminateCapability,
})
```

Creates a new [Isolate] object with a restricted set of capabilities.

The port should be a control port for an isolate, as taken from another `Isolate` object.

The capabilities should be the subset of the capabilities that are available to the original isolate. Capabilities of an isolate are locked to that isolate, and have no effect anywhere else, so the capabilities should come from the same isolate as the control port.

Can also be used to create an [Isolate] object from a control port, and any available capabilities, that have been sent through a [SendPort].

Example:

```dart
Isolate isolate = findSomeIsolate();
Isolate restrictedIsolate = Isolate(isolate.controlPort);
untrustedCode(restrictedIsolate);
```

This example creates a new `Isolate` object that cannot be used to pause or terminate the isolate. All the untrusted code can do is to inspect the isolate and see uncaught errors or when it terminates.

## 静态属性

### beforeNextEvent

Argument to `ping` and `kill`: Ask for action before the next event.

### current

no setter
An [Isolate] object representing the current isolate.

The current isolate for code using [current] is the isolate running the code.

The isolate object provides the capabilities required to inspect, pause or kill the isolate, and allows granting these capabilities to others.

It is possible to pause the current isolate, but doing so _without_ first passing the ability to resume it again to another isolate, is a sure way to hang your program.

### immediate

Argument to `ping` and `kill`: Ask for immediate action.

### packageConfig

no setter
The location of the package configuration file of the current isolate.

If the isolate was spawned without specifying its package configuration file then the returned value is `null`.

Otherwise, the returned value is an absolute URI specifying the location of isolate's package configuration file.

The package configuration file is usually named `package_config.json`, and you can use [`package:package_config`](https://pub.dev/documentation/package_config/latest/) to read and parse it.

### packageConfigSync

no setter
The location of the package configuration file of the current isolate.

If the isolate was spawned without specifying its package configuration file then the returned value is `null`.

Otherwise, the returned value is an absolute URI specifying the location of isolate's package configuration file.

The package configuration file is usually named `package_config.json`, and you can use [`package:package_config`](https://pub.dev/documentation/package_config/latest/) to read and parse it.

## 静态方法

### create

```dart
Isolate create({String? debugName})
```

Create a new isolate in the current isolate group.

Similar to `Dart_CreateIsolateInGroup` Dart VM C API.

The isolate has been created, but its event loop is not running.

To start processing isolate's messages:

- start isolate's event loop synchronously on the current thread by calling [Isolate.runEventLoopSync]
- integrate isolate's event loop with an external event loop by registering event callback ([Isolate.onEvent]) to forward event notifications to an external event loop and then draining pending events ([Isolate.handleEvent]) from that event loop.

### exit

```dart
Never exit([SendPort? finalMessagePort, Object? message])
```

Terminates the current isolate synchronously.

This operation is potentially dangerous and should be used judiciously. The isolate stops operating _immediately_. It throws if the optional [message] does not adhere to the limitations on what can be sent from one isolate to another (see [SendPort.send] for more details). It also throws if a [finalMessagePort] is associated with an isolate spawned outside of current isolate group, spawned via [spawnUri]. Please refer to [isolate group](https://dart.dev/language/concurrency#performance-and-isolate-groups) for more details about isolate groups.

If successful, a call to this method does not return. Pending `finally` blocks are not executed, control flow will not go back to the event loop, scheduled asynchronous asks will never run, and even pending isolate control commands may be ignored. (The isolate will send messages to ports already registered using [Isolate.addOnExitListener], but no further Dart code will run in the isolate.)

If [finalMessagePort] is provided, and the [message] can be sent through it (see [SendPort.send] for more details), then the message is sent through that port as the final operation of the current isolate. The isolate terminates immediately after that [SendPort.send] call returns.

If the port is a native port -- one provided by [ReceivePort.sendPort] or [RawReceivePort.sendPort] -- the system may be able to send this final message more efficiently than normal port communication between live isolates. In these cases this final message object graph will be reassigned to the receiving isolate without copying. Further, the receiving isolate will in most cases be able to receive the message in constant time.

### pinToCurrentThread

```dart
bool pinToCurrentThread()
```

Pin current isolate to the current OS thread.

Once an isolate is pinned to an OS thread it cannot be entered by any other OS thread. An attempt to acquire exclusive access to it from another thread will fail with an error.

Equivalent to `Dart_SetCurrentThreadOwnsIsolate` Dart VM C API.

Returns `true` on success and `false` otherwise (e.g. if target isolate is already pinned to another thread).

### resolvePackageUri

```dart
Future<Uri?> resolvePackageUri(Uri packageUri)
```

Resolves a `package:` URI to its actual location.

Returns the actual location of the file or directory specified by the [packageUri] `package:` URI.

If the [packageUri] is not a `package:` URI, it's returned as-is.

Returns `null` if [packageUri] is a `package:` URI, but either the current package configuration does not have a configuration for the package name of the URI, or the URI is not valid (doesn't start with `package:valid_package_name/`),

A `package:` URI is resolved to its actual location based on a package resolution configuration (see [packageConfig]) which specifies how to find the actual location of the file or directory that the `package:` URI points to.

The actual location corresponding to a `package:` URI is always a non-`package:` URI, typically a `file:` or possibly `http:` URI.

A program may be run in a way where source files are not available, and if so, the returned URI may not correspond to the actual file or directory or be `null`.

### resolvePackageUriSync

```dart
Uri? resolvePackageUriSync(Uri packageUri)
```

Resolves a `package:` URI to its actual location.

Returns the actual location of the file or directory specified by the [packageUri] `package:` URI.

If the [packageUri] is not a `package:` URI, it's returned as-is.

Returns `null` if [packageUri] is a `package:` URI, but either the current package configuration does not have a configuration for the package name of the URI, or the URI is not valid (doesn't start with `package:valid_package_name/`),

A `package:` URI is resolved to its actual location based on a package resolution configuration (see [packageConfig]) which specifies how to find the actual location of the file or directory that the `package:` URI points to.

The actual location corresponding to a `package:` URI is always a non-`package:` URI, typically a `file:` or possibly `http:` URI.

A program may be run in a way where source files are not available, and if so, the returned URI may not correspond to the actual file or directory or be `null`.

### run

```dart
Future<R> run(FutureOr<R> computation(), {String? debugName})
```

Runs [computation] in a new isolate and returns the result.

```dart
int slowFib(int n) =>
    n <= 1 ? 1 : slowFib(n - 1) + slowFib(n - 2);

// Compute without blocking current isolate.
var fib40 = await Isolate.run(() => slowFib(40));
```

If [computation] is asynchronous (returns a `Future<R>`) then that future is awaited in the new isolate, completing the entire asynchronous computation, before returning the result.

```dart
int slowFib(int n) =>
    n <= 1 ? 1 : slowFib(n - 1) + slowFib(n - 2);
Stream<int> fibStream() async* {
  for (var i = 0;; i++) yield slowFib(i);
}

// Returns `Future<int>`.
var fib40 = await Isolate.run(() => fibStream().elementAt(40));
```

If [computation] throws, the isolate is terminated and this function throws the same error.

```dart import:convert
Future<int> eventualError() async {
  await Future.delayed(const Duration(seconds: 1));
  throw StateError("In a bad state!");
}

try {
  await Isolate.run(eventualError);
} on StateError catch (e, s) {
  print(e.message); // In a bad state!
  print(LineSplitter.split("$s").first); // Contains "eventualError"
}
```

Any uncaught asynchronous errors will terminate the computation as well, but will be reported as a [RemoteError] because [addErrorListener] does not provide the original error object.

The result is sent using [exit], which means it's sent to this isolate without copying.

The [computation] function and its result (or error) must be sendable between isolates. Objects that cannot be sent include open files and sockets (see [SendPort.send] for details).

If [computation] is a closure then it may implicitly send unexpected state to the isolate due to limitations in the Dart implementation. This can cause performance issues, increased memory usage (see http://dartbug.com/36983) or, if the state includes objects that can't be spent between isolates, a runtime failure.

```dart import:convert import:io

void serializeAndWrite(File f, Object o) async {
  final openFile = await f.open(mode: FileMode.append);
  Future writeNew() async {
    // Will fail with:
    // "Invalid argument(s): Illegal argument in isolate message"
    // because `openFile` is captured.
    final encoded = await Isolate.run(() => jsonEncode(o));
    await openFile.writeString(encoded);
    await openFile.flush();
    await openFile.close();
  }

  if (await openFile.position() == 0) {
    await writeNew();
  }
}
```

In such cases, you can create a new function to call [Isolate.run] that takes all of the required state as arguments.

```dart import:convert import:io

void serializeAndWrite(File f, Object o) async {
  final openFile = await f.open(mode: FileMode.append);
  Future writeNew() async {
    Future<String> encode(o) => Isolate.run(() => jsonEncode(o));
    final encoded = await encode(o);
    await openFile.writeString(encoded);
    await openFile.flush();
    await openFile.close();
  }

  if (await openFile.position() == 0) {
    await writeNew();
  }
}
```

The [debugName] is only used to name the new isolate for debugging.

### spawn

```dart
Future<Isolate> spawn(
  void entryPoint(T message),
  T message, {
  bool paused = false,
  bool errorsAreFatal = true,
  SendPort? onExit,
  SendPort? onError,
  String? debugName,
})
```

Spawns an isolate that shares the same code as the current isolate.

The argument [entryPoint] specifies the initial function to call in the spawned isolate. The entry-point function is invoked in the new isolate with [message] as the only argument.

The [entryPoint] function must be able to be called with a single argument, that is, a function which accepts at least one positional parameter and has at most one required positional parameter. The function may accept any number of optional parameters, as long as it _can_ be called with just a single argument. If [entryPoint] is a closure then it may implicitly send unexpected state to the isolate due to limitations in the Dart implementation. This can cause performance issues, increased memory usage (see http://dartbug.com/36983) or, if the state includes objects that can't be spent between isolates, a runtime failure. See [run] for an example.

[message] must be sendable between isolates. Objects that cannot be sent include open files and sockets (see [SendPort.send] for details). Usually the initial [message] contains a [SendPort] so that the spawner and spawnee can communicate with each other.

If the [paused] parameter is set to `true`, the isolate will start up in a paused state, just before calling the [entryPoint] function with the [message], as if by an initial call of `isolate.pause(isolate.pauseCapability)`. To resume the isolate, call `isolate.resume(isolate.pauseCapability)`.

If the [errorsAreFatal], [onExit] and/or [onError] parameters are provided, the isolate will act as if, respectively, [setErrorsFatal], [addOnExitListener] and [addErrorListener] were called with the corresponding parameter and was processed before the isolate starts running.

If [debugName] is provided, the spawned [Isolate] will be identifiable by this name in debuggers and logging.

If [errorsAreFatal] is omitted, the platform may choose a default behavior or inherit the current isolate's behavior.

You can also call the [setErrorsFatal], [addOnExitListener] and [addErrorListener] methods on the returned isolate, but unless the isolate was started as [paused], it may already have terminated before those methods can complete.

Returns a future which will complete with an [Isolate] instance if the spawning succeeded. It will complete with an error otherwise.

One can expect the base memory overhead of an isolate to be in the order of 30 kb.

### spawnUri

```dart
Future<Isolate> spawnUri(
  Uri uri,
  List<String> args,
  message, {
  bool paused = false,
  SendPort? onExit,
  SendPort? onError,
  bool errorsAreFatal = true,
  bool? checked,
  Map<String, String>? environment,
  @Deprecated('The packages/ dir is not supported in Dart 2')
  Uri? packageRoot,
  Uri? packageConfig,
  bool automaticPackageResolution = false,
  String? debugName,
})
```

Spawns an isolate running the script file specified by [uri].

Creates and spawns a new isolate that runs the Dart program which has the [uri] file as the entry point that provides the `main` method. The new isolate belongs to a new [isolate group][], different from the isolate group of the spawning isolate.

[isolate group]: https://dart.dev/language/concurrency#performance-and-isolate-groups

The isolate starts executing the top-level `main` function of the library with the given URI.

The target `main` must be callable with zero, one or two arguments. Examples:

- `main()`
- `main(args)`
- `main(args, message)`

When present, the parameter `args` is set to the provided [args] list. When present, the parameter `message` is set to the initial [message]. A runtime error occurs if the [message] argument's runtime type cannot be assigned to the second parameter of the `main` method.

If the [paused] parameter is set to `true`, the isolate will start up in a paused state, as if by an initial call of `isolate.pause(isolate.pauseCapability)`. To resume the isolate, call `isolate.resume(isolate.pauseCapability)`.

If the [errorsAreFatal], [onExit] and/or [onError] parameters are provided, the isolate will act as if, respectively, [setErrorsFatal], [addOnExitListener] and [addErrorListener] were called with the corresponding parameter and was processed before the isolate starts running.

You can also call the [setErrorsFatal], [addOnExitListener] and [addErrorListener] methods on the returned isolate, but unless the isolate was started as [paused], it may already have terminated before those methods can complete.

The [checked] parameter controls whether asserts are enabled in the created isolate. In a production-mode program, the parameter is ignored, and assertions are always disabled in all isolates. Otherwise if a `true` or `false` value is provided, assertions are enabled or disabled, respectively, in the created isolate. If `null` or no argument is provided, asserts are enabled in the created isolate if and only if they are enabled in the spawning isolate.

It may not always be possible to honor the `checked` parameter. If the isolate code was pre-compiled, it may not be possible to change the checked mode setting dynamically. In that case, the `checked` parameter is ignored.

If the [packageConfig] parameter is provided, then it is used to find the location of a package resolution configuration file for the spawned isolate.

If the [automaticPackageResolution] parameter is provided, then the location of the package sources in the spawned isolate is automatically determined.

The [environment] is a mapping from strings to strings which the spawned isolate uses when looking up [String.fromEnvironment] values. The system may add its own entries to environment as well. If `environment` is omitted, the spawned isolate has the same environment declarations as the spawning isolate.

WARNING: The [environment] parameter is not implemented on all platforms yet.

If [debugName] is provided, the spawned [Isolate] will be identifiable by this name in debuggers and logging.

Returns a future that will complete with an [Isolate] instance if the spawning succeeded. It will complete with an error otherwise.

## 实例属性

### controlPort

Control port used to send control messages to the isolate.

The control port identifies the isolate.

An `Isolate` object allows sending control messages through the control port.

Some control messages require a specific capability to be passed along with the message (see [pauseCapability] and [terminateCapability]), otherwise the message is ignored by the isolate.

### debugName

no setter
The name of the [Isolate] displayed for debug purposes.

This can be set using the `debugName` parameter in [spawn] and [spawnUri].

This name does not uniquely identify an isolate. Multiple isolates in the same process may have the same `debugName`.

For a given isolate, this value will be the same as the values returned by `Dart_DebugName` in the C embedding API and the `debugName` property in [IsolateMirror].

### errors

no setter
Returns a broadcast stream of uncaught errors from the isolate.

Each error is provided as an error event on the stream.

The actual error object and stackTraces will not necessarily be the same object types as in the actual isolate, but they will always have the same [Object.toString] result.

This stream is based on [addErrorListener] and [removeErrorListener].

### isPinnedToCurrentThread

no setter
Whether the isolate is pinned to the current OS thread.

Equivalent to `Dart_GetCurrentThreadOwnsIsolate` Dart VM C API.

### onEvent

Event notify callback for the isolate.

Provided callback will be called once for every new event which isolate needs to react to. Pending events can be then later be drained by calling [Isolate.handleEvent].

Provided [callback] must be deeply immutable and will be called on an arbitrary thread and not necessarily within any isolate. See [NativeCallable.isolateGroupBound].

IMPORTANT: [Isolate.handleEvent] _MUST NOT_ be called from the `callback` as this will cause a dead-locks of the Dart execution environment.

Similar to `Dart_SetMessageNotifyCallback` Dart VM C API.

### pauseCapability

Capability granting the ability to pause the isolate.

This capability is required by [pause]. If the capability is `null`, or if it is not the correct pause capability of the isolate identified by [controlPort], then calls to [pause] will have no effect.

If the isolate is spawned in a paused state, use this capability as argument to the [resume] method in order to resume the paused isolate.

### terminateCapability

Capability granting the ability to terminate the isolate.

This capability is required by [kill] and [setErrorsFatal]. If the capability is `null`, or if it is not the correct termination capability of the isolate identified by [controlPort], then calls to those methods will have no effect.

## 实例方法

### addErrorListener

```dart
void addErrorListener(SendPort port)
```

Requests that uncaught errors of the isolate are sent back to [port].

The errors are sent back as two-element lists. The first element is a `String` representation of the error, usually created by calling `toString` on the error. The second element is a `String` representation of an accompanying stack trace, or `null` if no stack trace was provided. To convert this back to a [StackTrace] object, use [StackTrace.fromString].

Listening using the same port more than once does nothing. A port will only receive each error once, and will only need to be removed once using [removeErrorListener].

Closing the receive port that is associated with the port does not stop the isolate from sending uncaught errors, they are just going to be lost. Instead use [removeErrorListener] to stop receiving errors on [port].

Since isolates run concurrently, it's possible for it to exit before the error listener is established. To avoid this, start the isolate paused, add the listener and then resume the isolate.

### addOnExitListener

```dart
void addOnExitListener(SendPort responsePort, {Object? response})
```

Requests an exit message on [responsePort] when the isolate terminates.

The isolate will send [response] as a message on [responsePort] as the last thing before it terminates. It will run no further code after the message has been sent.

Adding the same port more than once will only cause it to receive one exit message, using the last response value that was added, and it only needs to be removed once using [removeOnExitListener].

If the isolate has terminated before it can receive this request, no exit message will be sent.

The [response] object must follow the same restrictions as enforced by [SendPort.send] when sending to an isolate from another isolate group; only simple values that can be sent to all isolates, like `null`, booleans, numbers or strings, are allowed.

Since isolates run concurrently, it's possible for it to exit before the exit listener is established, and in that case no response will be sent on [responsePort]. To avoid this, either use the corresponding parameter to the spawn function, or start the isolate paused, add the listener and then resume the isolate.

### handleEvent

```dart
void handleEvent()
```

Handle at most one pending event for the isolate.

This function does nothing if there are no pending events.

This function will block until it acquires exclusive access to the target isolate. Isolate can only be entered for synchronous execution between turns of its event loop, when no other thread is executing code in the target isolate.

Similar to `Dart_HandleMessage` Dart VM C API.

### kill

```dart
void kill({int priority = beforeNextEvent})
```

Requests the isolate to shut down.

The isolate is requested to terminate itself. The [priority] argument specifies when this must happen.

The [priority], when provided, must be one of [immediate] or [beforeNextEvent] (the default). The shutdown is performed at different times depending on the priority:

- `immediate`: The isolate shuts down as soon as possible. Control messages are handled in order, so all previously sent control events from this isolate will all have been processed. The shutdown should happen no later than if sent with `beforeNextEvent`. It may happen earlier if the system has a way to shut down cleanly at an earlier time, even during the execution of another event.
- `beforeNextEvent`: The shutdown is scheduled for the next time control returns to the event loop of the receiving isolate, after the current event, and any already scheduled control events, are completed.

If [terminateCapability] is `null`, or it's not the terminate capability of the isolate identified by [controlPort], the kill request is ignored by the receiving isolate.

### pause

```dart
Capability pause([Capability? resumeCapability])
```

Requests the isolate to pause.

When the isolate receives the pause command, it stops processing events from the event loop queue. It may still add new events to the queue in response to, e.g., timers or receive-port messages. When the isolate is resumed, it starts handling the already enqueued events.

The pause request is sent through the isolate's command port, which bypasses the receiving isolate's event loop. The pause takes effect when it is received, pausing the event loop as it is at that time.

The [resumeCapability] is used to identity the pause, and must be used again to end the pause using [resume]. If [resumeCapability] is omitted, a new capability object is created and used instead.

If an isolate is paused more than once using the same capability, only one resume with that capability is needed to end the pause.

If an isolate is paused using more than one capability, each pause must be individually ended before the isolate resumes.

Returns the capability that must be used to end the pause. This is either [resumeCapability], or a new capability when [resumeCapability] is omitted.

If [pauseCapability] is `null`, or it's not the pause capability of the isolate identified by [controlPort], the pause request is ignored by the receiving isolate.

### ping

```dart
void ping(
  SendPort responsePort, {
  Object? response,
  int priority = immediate,
})
```

Requests that the isolate send [response] on the [responsePort].

The [response] object must follow the same restrictions as enforced by [SendPort.send] when sending to an isolate from another isolate group; only simple values that can be sent to all isolates, like `null`, booleans, numbers or strings, are allowed.

If the isolate is alive, it will eventually send `response` (defaulting to `null`) on the response port.

The [priority] must be one of [immediate] or [beforeNextEvent]. The response is sent at different times depending on the ping type:

- `immediate`: The isolate responds as soon as it receives the control message. This is after any previous control message from the same isolate has been received and processed, but may be during execution of another event.
- `beforeNextEvent`: The response is scheduled for the next time control returns to the event loop of the receiving isolate, after the current event, and any already scheduled control events, are completed.

### removeErrorListener

```dart
void removeErrorListener(SendPort port)
```

Stops listening for uncaught errors from the isolate.

Requests for the isolate to not send uncaught errors on [port]. If the isolate isn't expecting to send uncaught errors on [port], because the port hasn't been added using [addErrorListener], or because it has already been removed, the request is ignored.

If the same port has been passed via [addErrorListener] more than once, only one call to `removeErrorListener` is needed to stop it from receiving uncaught errors.

Uncaught errors message may still be sent by the isolate until this request is received and processed.

### removeOnExitListener

```dart
void removeOnExitListener(SendPort responsePort)
```

Stops listening for exit messages from the isolate.

Requests for the isolate to not send exit messages on [responsePort]. If the isolate isn't expecting to send exit messages on [responsePort], because the port hasn't been added using [addOnExitListener], or because it has already been removed, the request is ignored.

If the same port has been passed via [addOnExitListener] more than once, only one call to `removeOnExitListener` is needed to stop it from receiving exit messages.

Closing the receive port that is associated with the [responsePort] does not stop the isolate from sending uncaught errors, they are just going to be lost.

An exit message may still be sent if the isolate terminates before this request is received and processed.

### resume

```dart
void resume(Capability resumeCapability)
```

Resumes a paused isolate.

Sends a message to an isolate requesting that it ends a pause that was previously requested.

When all active pause requests have been cancelled, the isolate will continue processing events and handling normal messages.

If the [resumeCapability] is not one that has previously been used to pause the isolate, or it has already been used to resume from that pause, the resume call has no effect.

### runEventLoopSync

```dart
void runEventLoopSync()
```

Run event loop for the target isolate synchronously on the current thread.

This function will block until it acquires exclusive access to the target isolate. Isolate can only be entered for synchronous execution between turns of its event loop, when no other thread is executing code in the target isolate.

This function will return once the isolate has no open keep-alive receive ports.

The isolate will be marked as pinned to the current thread.

Similar to `Dart_RunLoop` Dart VM C API, but unlike `Dart_RunLoop` this function executes isolate's event loop on the current thread instead of delegating it into the thread-pool.

Throws an error if target isolate is pinned to another thread or already has an event loop running.

### runSync

```dart
R runSync(R Function() f)
```

Execute the given function in the context of the given isolate.

This function will throw if target isolate is running.

Throws an error if target isolate is pinned to another thread and thus can't be entered from this thread. See [pinToCurrentThread] and [isPinnedToCurrentThread].

Throws an error if the target isolate belongs to another isolate group.

Throws an error if [f] is not deeply immutable.

Throws an error if result returned by [f] is not deeply immutable.

### setErrorsFatal

```dart
void setErrorsFatal(bool errorsAreFatal)
```

Sets whether uncaught errors will terminate the isolate.

If errors are fatal, any uncaught error will terminate the isolate event loop and shut down the isolate.

This call requires the [terminateCapability] for the isolate. If the capability is absent or incorrect, no change is made.

Since isolates run concurrently, it's possible for the receiving isolate to exit due to an error, before a request, using this method, has been received and processed. To avoid this, either use the corresponding parameter to the spawn function, or start the isolate paused, set errors non-fatal and then resume the isolate.

### shutdownSync

```dart
void shutdownSync()
```

Shut down target isolate.

Shutting down the isolate stops its event loop without processing any pending messages and closes all open receive ports owned by the isolate.

This function will block until it acquires exclusive access to the target isolate. Isolate can only be entered for synchronous execution between turns of its event loop, when no other thread is executing code in the target isolate.
