---
title: Zone
slug: Zone-class
---

Zone 表示一个在异步调用过程中保持稳定的环境。

所有代码都在某个 Zone 的上下文中执行，代码可以通过 [Zone.current] 获取当前所在的 Zone。最初的 `main` 函数运行在默认 Zone（[Zone.root]）的上下文中。可以使用 [runZoned] 或 [runZonedGuarded] 创建一个新 Zone 并在其中运行代码，从而让代码运行在另一个 Zone 中；也可以使用 [Zone.run]，在某个已存在的 Zone（该 Zone 可能是之前通过 [Zone.fork] 创建的）的上下文中运行代码。

开发者可以创建一个新 Zone，用它覆盖某个已有 Zone 的部分功能。例如，自定义 Zone 可以替换或修改 `print`、计时器、微任务的行为，或者修改未捕获错误的处理方式。

[Zone] 类不可被子类化，但用户可以通过 [ZoneSpecification] 派生（fork）一个已有的 Zone（通常是 [Zone.current]）来提供自定义 Zone。这类似于创建一个继承自基类 `Zone` 并重写部分方法的新类，只不过实际上并没有创建新类；取而代之的是，被重写的方法以函数的形式提供，这些函数显式地接收相当于自身类、"super" 类以及 `this` 对象的参数。

异步回调总是在被调度时所在的 Zone 上下文中运行。这一机制通过两个步骤实现：1. 首先使用 [registerCallback]、[registerUnaryCallback] 或 [registerBinaryCallback] 之一注册回调。这样 Zone 就能记录该回调的存在，并可能对其进行修改（通过返回一个不同的回调）。执行注册的代码（例如 `Future.then`）也会记住当前 Zone，以便之后能在该 Zone 中运行回调。2. 在稍后的某个时刻，已注册的回调会使用 [run]、[runUnary] 或 [runBinary] 之一，在之前记住的那个 Zone 中运行。

这些细节都由平台代码在内部处理，大多数用户不需要关心。但是，底层系统所提供的新异步操作的开发者，必须遵循这一协议才能与 Zone 兼容。

为方便起见，Zone 提供了 [bindCallback]（以及对应的 [bindUnaryCallback] 和 [bindBinaryCallback]），让代码更容易遵守 Zone 约定：这些函数会先调用对应的 `register` 函数，然后对返回的函数进行包装，使其在之后被异步调用时运行在当前 Zone 中。

类似地，当回调需要通过 [Zone.runGuarded] 调用时，Zone 也提供了 [bindCallbackGuarded]（以及对应的 [bindUnaryCallbackGuarded] 和 [bindBinaryCallbackGuarded]）。

## 构造函数

### _withSpecification

```dart
Zone._withSpecification(
  Zone? _parent,
  ZoneDelegate delegate,
  _ZoneRun? runOverride,
  _ZoneRunUnary? runUnaryOverride,
  _ZoneRunBinary? runBinaryOverride,
  _ZoneRegisterCallback? registerCallbackOverride,
  _ZoneRegisterUnaryCallback? registerUnaryCallbackOverride,
  _ZoneRegisterBinaryCallback? registerBinaryCallbackOverride,
  _ZoneErrorCallback? errorCallbackOverride,
  _ZoneScheduleMicrotask? scheduleMicrotaskOverride,
  _ZoneCreateTimer? createTimerOverride,
  _ZoneCreatePeriodicTimer? createPeriodicTimerOverride,
  _ZonePrint? printOverride,
  _ZoneFork? forkOverride,
  _ZoneHandleUncaughtError? handleUncaughtErrorOverride,
  _ZoneValues? zoneValuesOverride,
)
```

创建非根 Zone。

由 `fork` 方法结合 `ZoneSpecification` 调用。[Zone._withoutSpecification] 的作用与此函数相同，只是所有 Zone 函数参数均为 `null`。

`*Override` 这些 Zone 函数是此 Zone 引入的新 Zone 值。当构造函数获得对 `this` 的访问权限后，它们的 `.zone` 会被更新为此 Zone。如果某个 override 为 `null`，则该 Zone 值会被设置为父 Zone 的值。

### _withoutSpecification

```dart
Zone._withoutSpecification(
  Zone? _parent,
  ZoneDelegate delegate,
  _ZoneValues? zoneValuesOverride,
)
```

与 [Zone._withSpecification] 类似，只是所有 override 函数参数均为 `null`。

## 静态属性

### current

no setter
当前处于活动状态的 Zone。

### root

根 Zone。

所有 Isolate 入口函数（`main` 或被派生出的函数）都从根 Zone 开始运行（也就是说，在入口函数被调用时，[Zone.current] 与 [Zone.root] 是同一个 Zone）。如果没有创建自定义 Zone，程序的其余部分将始终运行在根 Zone 中。

根 Zone 实现了所有 Zone 操作的默认行为。许多方法（例如 [registerCallback]）只做该函数所需的最基本工作，仅作为供自定义 Zone 使用的钩子而存在；而另一些方法（例如 [scheduleMicrotask]）则会与底层系统交互，以实现所需的行为。

## 实例属性

### errorZone

no setter
错误 Zone 负责处理未捕获的错误。

它是此 Zone 最近的、提供了 [handleUncaughtError] 方法的父 Zone。

Future 中的异步错误永远不会跨越拥有不同错误处理器的 Zone 边界。

示例：

```dart
import 'dart:async';

main() {
  var future;
  runZonedGuarded(() {
    // 该异步错误会被自定义 Zone 捕获，
    // 并打印出 'asynchronous error'。
    future = Future.error("asynchronous error");
  }, (error) { print(error); });  // 创建一个带有错误处理器的 Zone。
  // 以下的 `catchError` 处理器永远不会被调用，因为
  // 由 `runZonedGuarded` 调用创建的自定义 Zone
  // 已经提供了错误处理器。
  future.catchError((error) { throw "is never reached"; });
}
```

另请注意，错误同样也无法进入拥有不同错误处理器的子 Zone：

```dart
import 'dart:async';

main() {
  runZonedGuarded(() {
    // 下面的异步错误*不会*被嵌套 Zone 中的 `catchError` 捕获，
    // 因为错误不会跨越拥有不同错误处理器的 Zone 边界。
    // 该错误会由当前的错误处理器处理，
    // 并打印 "Caught by outer zone: asynchronous error"。
    var future = Future.error("asynchronous error");
    runZonedGuarded(() {
      future.catchError((e) { throw "is never reached"; });
    }, (error, stack) { throw "is never reached"; });
  }, (error, stack) { print("Caught by outer zone: $error"); });
}
```

### parent

no setter
此 Zone 的父 Zone。

如果 `this` 是 [root] Zone，则该值为 `null`。

Zone 由某个已有 Zone 上调用 [fork] 创建，或者由 [runZoned] 派生（fork）[current] Zone 创建。新 Zone 的父 Zone 就是它被派生自的那个 Zone。

## 实例方法

### bindBinaryCallback

```dart
ZoneBinaryCallback<R, T1, T2> bindBinaryCallback(
  R Function(T1, T2) callback,
)
```

注册所提供的 [callback]，并返回一个将在此 Zone 中执行的函数。

等价于：

```dart
ZoneCallback registered = registerBinaryCallback(callback);
return (arg1, arg2) => this.runBinary(registered, arg1, arg2);
```

### bindBinaryCallbackGuarded

```dart
void Function(T1, T2) bindBinaryCallbackGuarded(
  void Function(T1, T2) callback,
)
```

注册所提供的 [callback]，并返回一个将在此 Zone 中执行的函数。

等价于：

```dart
 ZoneCallback registered = registerBinaryCallback(callback);
 return (arg1, arg2) => this.runBinaryGuarded(registered, arg1, arg2);
```

### bindCallback

```dart
ZoneCallback<R> bindCallback(R Function() callback)
```

注册所提供的 [callback]，并返回一个将在此 Zone 中执行的函数。

等价于：

```dart
ZoneCallback registered = this.registerCallback(callback);
return () => this.run(registered);
```

### bindCallbackGuarded

```dart
void Function() bindCallbackGuarded(void Function() callback)
```

注册所提供的 [callback]，并返回一个将在此 Zone 中执行的函数。

当该函数执行时，错误会被捕获并当作未捕获错误处理。

等价于：

```dart
ZoneCallback registered = this.registerCallback(callback);
return () => this.runGuarded(registered);
```

### bindUnaryCallback

```dart
ZoneUnaryCallback<R, T> bindUnaryCallback(R Function(T) callback)
```

注册所提供的 [callback]，并返回一个将在此 Zone 中执行的函数。

等价于：

```dart
ZoneCallback registered = this.registerUnaryCallback(callback);
return (arg) => this.runUnary(registered, arg);
```

### bindUnaryCallbackGuarded

```dart
void Function(T) bindUnaryCallbackGuarded(void Function(T) callback)
```

注册所提供的 [callback]，并返回一个将在此 Zone 中执行的函数。

当该函数执行时，错误会被捕获并当作未捕获错误处理。

等价于：

```dart
ZoneCallback registered = this.registerUnaryCallback(callback);
return (arg) => this.runUnaryGuarded(registered, arg);
```

### createPeriodicTimer

```dart
Timer createPeriodicTimer(
  Duration period,
  void Function(Timer timer) callback,
)
```

创建一个周期性 [Timer]，其回调会在此 Zone 中执行。

### createTimer

```dart
Timer createTimer(Duration duration, void Function() callback)
```

创建一个 [Timer]，其回调会在此 Zone 中执行。

### errorCallback

```dart
AsyncError? errorCallback(Object error, StackTrace? stackTrace)
```

在错误以编程方式被添加到 [Future] 或 [Stream] 时对其进行拦截。

在调用 [Completer.completeError]、[StreamController.addError]，或某些 [Future] 构造函数时，当前 Zone 可以拦截并替换该错误。

当错误被直接接收时（例如通过 [Future.error]），或者当错误被同步捕获时（例如通过 [Future.sync]），Future 构造函数会调用此函数。

无法保证一个错误只会通过 [errorCallback] 发送一次。使用中间控制器或 completer 的库，最终可能会多次调用 [errorCallback]。

如果不需要替换，则返回 `null`；否则返回一个 [AsyncError] 实例，其中包含新的错误与堆栈跟踪对。

自定义 Zone 可以拦截此操作。

将同步错误转换为异步错误的新异步原语的实现，很少需要调用 [errorCallback]，因为错误通常是通过 Future 的 completer 或 Stream 的 controller 报告的。

### fork

```dart
Zone fork({
  ZoneSpecification? specification,
  Map<Object?, Object?>? zoneValues,
})
```

创建一个新 Zone，作为此 Zone 的子 Zone。

新 Zone 使用给定 [specification] 中的闭包来覆盖父 Zone 的行为。[specification] 中所有为 `null` 的条目都会继承父 Zone（`this`）的行为。

新 Zone 会继承此 Zone 已存储的值（通过 [operator []] 访问），并用 [zoneValues] 中的值对其进行更新，这既可以添加新值，也可以覆盖已有的值。

请注意，fork 操作是可以被拦截的。因此，一个 Zone 可以更改 Zone 规范（或 Zone 值），从而让父 Zone 完全掌控子 Zone。

### handleUncaughtError

```dart
void handleUncaughtError(Object error, StackTrace stackTrace)
```

处理未捕获的异步错误。

此函数处理两类异步错误：1. 在异步回调中抛出但未被捕获的错误，例如传给 [Timer.run] 的函数中的一处 `throw`。2. 通过 [Future] 和 [Stream] 链传递、但没有注册任何错误处理器的异步错误。大多数异步类（例如 [Future] 或 [Stream]）会将错误推送给它们的监听者。错误会按这种方式持续传播，直到某个监听者处理了该错误（例如通过 [Future.catchError]），或者不再有可用的监听者为止。在后一种情况下，Future 和 Stream 会调用该 Zone 的 [handleUncaughtError]。

默认情况下，当由根 Zone 处理时，未捕获的异步错误会被当作未捕获的同步异常来处理。

### inSameErrorZone

```dart
bool inSameErrorZone(Zone otherZone)
```

此 Zone 与 [otherZone] 是否处于同一个错误 Zone 中。

如果两个 Zone 的 [errorZone] 相同，则它们处于同一个错误 Zone 中。

### print

```dart
void print(String line)
```

打印给定的 [line]。

全局的 `print` 函数会委托给当前 Zone 的 [print] 函数，这使得拦截打印操作成为可能。

示例：

```dart
import 'dart:async';

main() {
  runZoned(() {
    // 最终会打印："Intercepted: in zone"。
    print("in zone");
  }, zoneSpecification: new ZoneSpecification(
      print: (Zone self, ZoneDelegate parent, Zone zone, String line) {
    parent.print(zone, "Intercepted: $line");
  }));
}
```

### registerBinaryCallback

```dart
ZoneBinaryCallback<R, T1, T2> registerBinaryCallback(
  R Function(T1, T2) callback,
)
```

在此 Zone 中注册给定的回调。

与 [registerCallback] 类似，但用于二元回调。

### registerCallback

```dart
ZoneCallback<R> registerCallback(R Function() callback)
```

在此 Zone 中注册给定的回调。

在实现使用回调的异步原语时，必须在用户提供回调的地方，使用 [registerCallback] 对该回调进行注册。这样 Zone 就可以同时记录它所需要的其他信息，甚至可以对回调进行包装，以便该回调之后在同一个 Zone 中运行时（使用 [run]）已经准备就绪。例如，某个 Zone 可能会选择在注册时保存当时的堆栈跟踪，并将其与回调一并存储。

返回应当用来替代所提供 [callback] 的回调。通常 Zone 会直接返回原始回调。

自定义 Zone 可以拦截此操作。[Zone.root] 中的默认实现会原样返回原始回调。

### registerUnaryCallback

```dart
ZoneUnaryCallback<R, T> registerUnaryCallback(
  R Function(T) callback,
)
```

在此 Zone 中注册给定的回调。

与 [registerCallback] 类似，但用于一元回调。

### run

```dart
R run(R action())
```

在此 Zone 中执行 [action]。

默认情况下（如 [root] Zone 中的实现），运行 [action] 时会将 [current] 设置为此 Zone。

如果 [action] 抛出异常，该同步异常不会被 Zone 的错误处理器捕获。如需实现这一点，请使用 [runGuarded]。

由于只有根 Zone 才能修改 [current] 的值，因此拦截 run 操作的自定义 Zone 应始终委托给它们的父 Zone，可以在调用前后执行自己的操作。

### runBinary

```dart
R runBinary(
  R action(T1 argument1, T2 argument2),
  T1 argument1,
  T2 argument2,
)
```

在此 Zone 中，使用 [argument1] 和 [argument2] 执行给定的 [action]。

与 [run] 类似，区别在于 [action] 被调用时接收两个参数，而不是零个参数。

### runBinaryGuarded

```dart
void runBinaryGuarded(
  void Function(T1, T2) action,
  T1 argument1,
  T2 argument2,
)
```

在此 Zone 中，使用 [argument1] 和 [argument2] 执行给定的 [action]，并捕获同步错误。

参见 [runGuarded]。

### runGuarded

```dart
void runGuarded(void Function() action)
```

在此 Zone 中执行给定的 [action]，并捕获同步错误。

此函数等价于：

```dart
try {
  this.run(action);
} catch (e, s) {
  this.handleUncaughtError(e, s);
}
```

参见 [run]。

### runUnary

```dart
R runUnary(R action(T argument), T argument)
```

在此 Zone 中，使用 [argument] 执行给定的 [action]。

与 [run] 类似，区别在于 [action] 被调用时接收一个 [argument]，而不是零个参数。

### runUnaryGuarded

```dart
void runUnaryGuarded(void Function(T) action, T argument)
```

在此 Zone 中，使用 [argument] 执行给定的 [action]，并捕获同步错误。

参见 [runGuarded]。

### scheduleMicrotask

```dart
void scheduleMicrotask(void Function() callback)
```

在此 Zone 中异步运行 [callback]。

全局的 `scheduleMicrotask` 会委托给 [current] Zone 的 [scheduleMicrotask]。根 Zone 的实现会与底层系统交互，将给定的回调调度为一个微任务。

自定义 Zone 可以拦截此操作（例如对给定的 [callback] 进行包装），或者实现自己的微任务调度器。在后一种情况下，它们通常仍会使用父 Zone 的 [ZoneDelegate.scheduleMicrotask]，以便挂接到现有的事件循环上。

## 操作符

### []

```dart
dynamic operator [](Object? key)
```

获取与 [key] 关联的 Zone 值。

如果此 Zone 不包含该值，则会在父 Zone 中查找相同的 key。如果找不到 [key]，则返回 `null`。

任何对象都可以用作 key，只要它具有兼容的 `operator ==` 和 `hashCode` 实现即可。通过控制对 key 的访问，Zone 可以授予或拒绝对该 Zone 值的访问权限。
