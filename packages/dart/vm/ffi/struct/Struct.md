---
title: Struct
slug: Struct-class
---

所有 FFI 结构体类型的超类型。

FFI 结构体类型应继承此类，并声明与底层原生结构体对应的字段。

在 [Struct] 子类声明中，字段声明会自动获得一个设置器和获取器实现，用于访问原生结构体在内存中的字段。

[Struct] 子类声明中的所有字段声明，要么类型为 [int] 或 [double] 并带有表示原生类型的 [NativeType] 注解，要么类型必须是 [Pointer]、[Array]，或 [Struct] 或 [Union] 的子类型。例如：

```c
typedef struct {
 int a;
 float b;
 void* c;
} my_struct;
```

```dart
final class MyStruct extends Struct {
  @Int32()
  external int a;

  @Float()
  external double b;

  external Pointer<Void> c;
}
```

[Struct] 子类的字段声明**必须**标记为 `external`。结构体子类直接指向一处原生内存位置（[Pointer]）或 Dart 内存位置（[TypedData]），external 字段的获取器和设置器实现会直接从该位置的相应偏移处读写字节，因此不允许同时存在非原生的字段。

不能通过生成式构造函数创建结构体子类的实例。相反，可以通过 [StructPointer.ref]、[Struct.create]、FFI 调用的返回值、FFI 回调的参数、[StructArray]，以及访问 [Struct] 字段来创建实例。要创建由原生内存支撑的实例，请使用 [StructPointer.ref]；要创建由 Dart 内存支撑的实例，请使用 [Struct.create]。

## 构造函数

### new

```dart
Struct()
```

构造一个指向 [nullptr] 的引用。

请使用 [StructPointer] 的 `.ref` 来获得由原生内存支撑的结构体引用。

### _fromTypedData

```dart
Struct._fromTypedData(TypedData typedData, int offset, int sizeInBytes)
```

创建一个基于 [typedData] 的视图。

[typedData] 的字节长度必须至少为 [sizeInBytes]。

用于 [Struct] 的 `external` 公共构造函数中。

### _fromTypedDataBase

```dart
Struct._fromTypedDataBase(Object _typedDataBase, int _offsetInBytes)
```

创建一个基于 [TypedData] 或 [Pointer] 的视图。

用于 [StructPointer.ref]、FFI 调用和 FFI 回调中。

## 静态方法

### create

```dart
T create([TypedData typedData, int offset])
```

基于 [typedData] 中的字节创建一个结构体视图。

创建出的结构体子类实例，其数据将由 [TypedData.offsetInBytes] 加上 [offset] 乘以 [TypedData.elementSizeInBytes] 处开始的字节支撑。也就是说，子类声明的 external 实例变量的获取器和设置器，会从 [typedData] 的 [TypedData.buffer] 中，自 [TypedData.offsetInBytes] 加上 [offset] 乘以 [TypedData.elementSizeInBytes] 处起，读写其值。[typedData] 的 [TypedData.lengthInBytes] **必须**足以容纳该结构体子类的 [sizeOf]。_无论 [typedData] 是 [Uint8List]、[Float64List] 还是任何其他 [TypedData]，都不影响处理方式，它仅会通过其 [TypedData.buffer]、[TypedData.offsetInBytes] 和 [TypedData.lengthInBytes] 被当作 [ByteBuffer] 的一个视图来对待。_

如果省略 [typedData]，会在 Dart 堆上分配一块全新的 [ByteBuffer]，其字节数恰好等于所创建结构体的 [sizeOf]，用作存储结构体字段的内存。

如果提供了 [offset]，则对 [typedData] 的索引会偏移 [offset] 乘以 [TypedData.elementSizeInBytes]。

示例：

```dart import:typed_data
final class Point extends Struct {
  @Double()
  external double x;

  @Double()
  external double y;

  /// 创建由 Dart 管理的内存来保存一个 `Point`，
  /// 并返回该内存上的 `Point` 视图。
  factory Point(double x, double y) {
    return Struct.create()
      ..x = x
      ..y = y;
  }

  /// 创建基于 [typedData] 的 [Point] 视图。
  factory Point.fromTypedData(TypedData typedData) {
    return Struct.create(typedData);
  }
}
```

要从 [Pointer] 创建结构体对象，请使用 [StructPointer.ref]。
