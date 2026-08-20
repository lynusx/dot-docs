---
title: Finalizable
slug: Finalizable-class
---

标记接口（marker interface），用于标注不应过早被终结（finalize）的对象。

任何静态类型 _包含 `Finalizable`_ 的局部变量，都保证在执行流程离开该变量所在的代码块作用域之前一直存活。

如果满足以下任一条件，则称某类型 _包含 `Finalizable`_：

- 该类型是 `Finalizable` 的非 `Never` 子类型；或
- 该类型是 `T?` 或 `FutureOr<T>`，其中 `T` 包含 `Finalizable`。

换句话说，只要某个对象被这样的变量引用，就保证该对象**不会**被视为不可达，并且该变量本身在其整个作用域期间都被视为存活，即使它已经不再被引用也是如此。

_如果变量的类型上没有这个标记接口，只要该变量确定不会再被引用，其值就有可能在所在作用域完全执行结束之前被垃圾回收。这反过来可能触发 `NativeFinalizer` 执行回调。而当变量的类型包含 [Finalizable] 时，在当前使用该变量的代码执行完毕之前，会阻止 `NativeFinalizer` 的回调运行。_

例如，下面代码中 `finalizable` 会在 `someNativeCall` 执行期间保持存活：

```dart
void myFunction() {
  final finalizable = MyFinalizable(Pointer.fromAddress(0));
  someNativeCall(finalizable.nativeResource);
}

void someNativeCall(Pointer nativeResource) {
  // ..
}

class MyFinalizable implements Finalizable {
  final Pointer nativeResource;

  MyFinalizable(this.nativeResource);
}
```

实现了 `Finalizable` 的类，其方法会在方法执行期间令 `this` 对象保持存活。_`this` 值被当作局部变量处理。_

例如，下面代码中 `myFunction` 里的 `this` 会在 `someNativeCall` 执行期间保持存活：

```dart
class MyFinalizable implements Finalizable {
  final Pointer nativeResource;

  MyFinalizable(this.nativeResource);

  void myFunction() {
    someNativeCall(nativeResource);
  }
}

void someNativeCall(Pointer nativeResource) {
  // ..
}
```

好的做法是把涉及可终结对象（finalizable）的逻辑实现为该类（实现了 [Finalizable]）的方法。

如果在声明该变量的代码块作用域内部创建了一个闭包，且该闭包中包含对该变量的任何引用，那么只要该闭包对象仍然存在，或者该闭包的函数体仍在执行，该变量就会保持存活。

例如，下面代码中 `finalizable` 会由闭包对象保持存活，直到闭包函数体结束：

```dart
void doSomething() {
  final resourceAction = myFunction();
  resourceAction(); // 在此调用返回之前，`finalizable` 都保持存活。
}

void Function() myFunction() {
  final finalizable = MyFinalizable(Pointer.fromAddress(0));
  return () {
    someNativeCall(finalizable.nativeResource);
  };
}

void someNativeCall(Pointer nativeResource) {
  // ..
}

class MyFinalizable implements Finalizable {
  final Pointer nativeResource;

  MyFinalizable(this.nativeResource);
}
```

只有被捕获（captured）的变量才会被闭包保持存活，并非所有变量都会如此。

例如，下面代码中返回的闭包对象**不会**让 `finalizable` 保持存活：

```dart
void Function() myFunction() {
  final finalizable = MyFinalizable(Pointer.fromAddress(0));
  final nativeResource = finalizable.nativeResource;
  return () {
    someNativeCall(nativeResource);
  };
}

void someNativeCall(Pointer nativeResource) {
  // ..
}

class MyFinalizable implements Finalizable {
  final Pointer nativeResource;

  MyFinalizable(this.nativeResource);
}
```

如果从某个可终结（finalizable）对象中提取出的资源，其生命周期超出了该可终结变量所在的作用域，这很可能是一个错误。

`Finalizable` 变量的这一行为同样适用于异步函数。只要在声明该变量的作用域内，或在捕获该变量的闭包中，仍有可能执行代码，此类变量就会保持存活，即使执行过程中存在异步延迟也是如此。

例如，下面代码中 `finalizable` 会在 `await someAsyncCall()` 期间保持存活：

```dart
Future<void> myFunction() async {
  final finalizable = MyFinalizable();
  await someAsyncCall();
}

Future<void> someAsyncCall() async {
  // ..
}

class MyFinalizable implements Finalizable {
  // ..
}
```

同样，在异步代码中，如果从某个可终结对象提取出的资源，其生命周期超出了该可终结变量所在的作用域，这很可能是一个错误。如果必须从 `Finalizable` 中提取资源，应确保定义该 Finalizable 的作用域比该资源存活得更久，具体做法是对所有使用该资源的异步代码都 `await`。

例如，下面代码中，`this` 会一直保持存活，直到 `useAsync1` 中不再使用 `resource` 为止；而在 `useAsync2` 和 `useAsync3` 中则不是这样：

```dart
class MyFinalizable {
  final Pointer<Int8> resource;

  MyFinalizable(this.resource);

  Future<int> useAsync1() async {
    return await useResource(resource);
  }

  Future<int> useAsync2() async {
    return useResource(resource);
  }

  Future<int> useAsync3() {
    return useResource(resource);
  }
}

/// 返回的 future 完成后不再使用 [resource]。
Future<int> useResource(Pointer<Int8> resource) async {
  return resource.value;
}
```

_异步函数有可能在某个 `await` 处发生*停滞*（stall），使得运行时系统能够判定这个 `await` 绝无可能完成。在这种情况下，该 `await` 之后的任何代码都不会再执行，包括 `finally` 代码块，此时该变量可能会与其他一切一同被视为已死亡。_

如果你不打算自行保持某个变量存活，请确保将可终结对象本身传递给其他函数，而不是只传递它的资源。

例如，下面代码中，一旦 `myFunction` 运行到其作用域末尾，`finalizable` 就不会再被 `myFunction` 保持存活，尽管此时 `someAsyncCall` 可能仍在继续执行。不过，`finalizable` 会被 `someAsyncCall` 自身保持存活：

```dart
void myFunction() {
  final finalizable = MyFinalizable();
  someAsyncCall(finalizable);
}

Future<void> someAsyncCall(MyFinalizable finalizable) async {
  // ..
}

class MyFinalizable implements Finalizable {
  // ..
}
```
