---
title: VarArgs
slug: VarArgs-class
---

C 语言中传递的可变参数（variadic argument）的类型。

[NativeFunction] 中的签名需要指定 FFI 调用中每个实际参数所使用的确切类型。

以在 C 语言中调用 `printf` 为例。

```c
int printf(const char *format, ...);

void call_printf() {
  int a = 4;
  double b = 5.5;
  const char* format = "...";
  printf(format, a, b);
}
```

要从 Dart 直接调用带有这两种参数类型的 `printf`，可按如下方式定义原生类型：

```dart
/// `int printf(const char *format, ...)`，以 `int` 和 `double` 作为
/// 可变参数。
typedef NativePrintfIntDouble =
    Int Function(Pointer<Char>, VarArgs<(Int, Double)>);
```

注意 `VarArgs` 类型实参内部的记录（record）类型。

如果只传入单个可变参数，该记录类型必须带有一个尾随逗号：

```dart continued
/// `int printf(const char *format, ...)`，仅以 `int` 作为可变参数。
typedef NativePrintfInt = Int Function(Pointer<Char>, VarArgs<(Int,)>);
```

当以不同的可变参数类型调用同一个可变参数函数时，需要创建多个绑定。为避免对同一个符号执行多次 [DynamicLibrary.lookup]，可以对该符号的指针做类型转换：

```dart continued
final dylib = DynamicLibrary.executable();
final printfPointer = dylib.lookup('printf');
final void Function(Pointer<Char>, int, double) printfIntDouble =
    printfPointer.cast<NativeFunction<NativePrintfIntDouble>>().asFunction();
final void Function(Pointer<Char>, int) printfInt =
    printfPointer.cast<NativeFunction<NativePrintfInt>>().asFunction();
```

如果不传入任何可变参数，则必须为 `VarArgs` 传入一个空记录类型：

```dart
/// `int printf(const char *format, ...)`，不带任何可变参数。
typedef NativePrintfNoVarArgs = Int Function(Pointer<Char>, VarArgs<()>);
```

[VarArgs] 必须是最后一个参数。

[VarArgs] 在 Dart 代码中不可构造，仅作为类型签名中的标记使用。
