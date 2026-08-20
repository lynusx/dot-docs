---
title: Pointer
slug: Pointer-class
---

表示指向原生 C 内存的指针，不能被继承。

## 构造函数

### fromAddress

```dart
Pointer.fromAddress(int ptr)
```

由原始整数构造。

## 静态方法

### fromFunction

```dart
Pointer<NativeFunction<T>> fromFunction(
  @DartRepresentationOf('T') Function f, [
  Object? exceptionalReturn,
])
```

将 Dart 函数转换为 C 函数指针，自动封送（marshal）参数和返回值。

如果调用 `f()` 时抛出异常，该原生函数会返回 `exceptionalReturn`，其类型必须可赋值给 `f` 的返回类型。

返回的函数地址只能在当前 Isolate 的 mutator（主）线程上调用，如果在其他任何线程上调用，将导致进程中止。要创建可从任意线程调用的回调，请使用 [NativeCallable.listener]。

返回的指针会在当前 Isolate 的生命周期内一直保持有效。该指针所属的 Isolate 终止之后，从原生代码调用它将导致未定义行为。

[Pointer.fromFunction] 只接受静态函数或顶层函数。要从任意 Dart 函数或闭包创建回调，请使用 [NativeCallable.isolateLocal]。

## 实例属性

### address

无设置器
访问原始指针值。在 32 位系统上，结果的高 32 位为 0。

### hashCode

无设置器
Pointer 的哈希码仅取决于其地址。

## 实例方法

### cast

```dart
Pointer<U> cast()
```

将此指针的地址重新解释为 [U] 类型的地址。

此函数完全不做检查，不会尝试验证该地址处的字节是否确实是 [U] 类型的合法原生值。

## 操作符

### ==

```dart
bool operator ==(Object other)
```

Pointer 的相等性仅取决于其地址。
