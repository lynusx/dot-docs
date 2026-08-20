---
title: Native
slug: Native-class
---

将 `external` 声明绑定到其原生实现的注解。

只能应用于静态和顶层函数、变量的 `external` 声明。

带有 [Native] 注解的 `external` 函数由原生代码实现，其实现位于 [assetId] 所指定的原生库中。类似地，带有 [Native] 注解的 `external` 变量通过读写原生内存来实现。

编译器和/或运行时提供从 [assetId] 到原生库的绑定，具体取决于目标平台。随后编译器/运行时可以在该原生库中解析/查找符号（标识符），找到对应的原生函数或原生全局变量，并将 `external` 的 Dart 函数或变量声明绑定到该原生声明。默认情况下，运行时期望原生符号与 Dart 中被注解的函数或变量同名，可以通过注解上的 [symbol] 参数覆盖这一默认行为。

用于函数时，[T] 必须是表示该原生函数参数和返回值类型的函数类型，其参数和返回值类型必须是 [NativeType] 的子类型。

用于变量时，[T] 必须是兼容的原生类型。例如，[int] 字段可以用 [Int32] 注解。

如果在 `@Native` 注解中省略了类型参数 [T]，则会根据该声明的静态类型进行推断，且必须满足以下约束：

对于函数或方法声明：

- 返回值类型必须是以下之一：
- [Pointer]
- `void`
- 复合类型的子类型，例如 [Struct] 或 [Union]
- 参数类型必须是复合类型或 [Pointer] 的子类型

对于变量声明，类型可以是以下任意一种：

- [Pointer]
- 复合类型的子类型，例如 [Struct] 或 [Union]

对于不可重新赋值的原生全局变量，可以在 Dart 中使用 `final` 变量或获取器，以防止对该原生字段进行修改。

示例：

```dart template:top
@Native<Int64 Function(Int64, Int64)>()
external int sum(int a, int b);

@Native()
external void free(Pointer p);

@Native<Int64>()
external int aGlobalInt;

@Native()
external final Pointer<Char> aGlobalString;
```

调用 `@Native` 函数，以及读写 `@Native` 变量时，会按以下顺序尝试解析 [symbol]：1. 指定的或默认的 [assetId]；2. 通过 `dart_api.h` 中的 `Dart_SetFfiNativeResolver` 设置的原生解析器；3. 当前进程。

这三者中**必须**至少有一个能为该符号提供绑定，否则方法调用或变量访问会失败。

注意：这是一项实验性功能，未来可能发生变化。

## 静态方法

### addressOf

```dart
Pointer<T> addressOf(@DartRepresentationOf('T') Object native)
```

[native] 实现的原生地址。

调用此函数时，[native] 参数必须是表示带有 [Native] 注解的变量或函数声明的表达式。对于变量声明，类型 [T] 必须与该 `@Native` 注解的类型参数使用相同的原生类型。对于函数声明，类型 [T] 必须是 `NativeFunction<F>`，其中 `F` 是该 `@Native` 注解的类型参数。

例如，对于暴露某函数的原生 C 库：

```C
#include <stdint.h>
int64_t sum(int64_t a, int64_t b) { return a + b; }
```

以下代码将 `sum` 绑定到一个 Dart 函数声明，并提取原生 `sum` 实现的地址：

```dart
import 'dart:ffi';

typedef NativeAdd = Int64 Function(Int64, Int64);

@Native<NativeAdd>()
external int sum(int a, int b);

void main() {
  Pointer<NativeFunction<NativeAdd>> addressSum = Native.addressOf(sum);
}
```

类似地，对于暴露某全局变量的原生 C 库：

```C
const char* myString;
```

以下代码将 `myString` 绑定到 Dart 中的一个顶层变量，并提取底层原生字段的地址：

```dart
import 'dart:ffi';

@Native()
external Pointer<Char> myString;

void main() {
  // 该指针指向加载器放置 `myString` 全局变量本身的内存位置。
  // 要获取字符串值，需直接读取 myString 字段。
  Pointer<Pointer<Char>> addressMyString = Native.addressOf(myString);
}
```

## 实例属性

### assetId

若未使用默认值，则表示解析 [symbol] 所在资源（asset）的 ID。

如果未指定资源名称，则默认使用当前库的 `library` 声明上通过 [DefaultAsset] 注解指定的资源 ID；如果当前库上没有 [DefaultAsset] 注解，则改用该库的 URI（作为字符串）。

示例（文件 `package:a/a.dart`）：

```dart template:top
@Native<Int64 Function(Int64, Int64)>()
external int sum(int a, int b);
```

示例 2（文件 `package:a/a.dart`）：

```dart template:none
@DefaultAsset('package:a/a.dart')
library a;

import 'dart:ffi';

@Native<Int64 Function(Int64, Int64)>()
external int sum(int a, int b);
```

示例 3（文件 `package:a/a.dart`）：

```dart template:top
@Native<Int64 Function(Int64, Int64)>(assetId: 'package:a/a.dart')
external int sum(int a, int b);
```

以上三个示例完全等价。

相比显式指定资源名称，优先使用库的 URI 作为资源名称；相比在 [Native] 注解中指定资源名称，优先在 `library` 声明上使用 [DefaultAsset]。

### isLeaf

该函数是否为叶子函数（leaf function）。

叶子函数是体量小、运行时间短、非阻塞的函数，不允许回调进 Dart 或使用任何 Dart VM API。调用叶子函数时会绕过标准 Dart 到原生调用流程中较重的部分，从而降低调用开销，使叶子调用比非叶子调用更快。但这也意味着执行叶子函数的线程无法与 Dart 运行时协作。一个运行时间长或阻塞的叶子函数，会延迟所有需要在某个 Isolate 组内全部线程间同步的操作，直到该叶子函数返回为止。例如，如果一个组内的某个 Isolate 正在尝试执行 GC，而另一个 Isolate 阻塞在某个叶子调用中，则前者必须暂停并等待，直到该叶子调用返回。

该值对原生字段没有意义。

### symbol

若未使用默认值，则表示待解析的原生符号。

如果未指定，用于原生函数查找的默认符号即为被注解函数的名称。

示例：

```dart template:top
@Native<Int64 Function(Int64, Int64)>()
external int sum(int a, int b);
```

示例 2：

```dart template:top
@Native<Int64 Function(Int64, Int64)>(symbol: 'sum')
external int sum(int a, int b);
```

以上两个示例完全等价。

尽可能省略 [symbol]。
