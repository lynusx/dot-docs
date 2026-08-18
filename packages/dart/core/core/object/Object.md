---
title: Object
slug: Object-class
---

除 `null` 外，所有 Dart 对象的基类。

由于 `Object` 是非空 Dart 类层次结构的根，因此除 `Null` 之外的所有 Dart 类都是 `Object` 的子类。

在定义类时，应考虑重写 [toString]，使其返回描述该类实例的字符串。可能还需要定义 [hashCode] 和 [operator ==]，具体做法参见 [`dart:core` 简介](https://dart.dev/libraries/dart-core) 中的 [实现映射键](https://dart.dev/libraries/dart-core#implementing-map-keys) 一节。

## 构造函数

### new

```dart
const Object()
```

创建一个新的 [Object] 实例。

[Object] 实例没有实际意义的状态，只能通过其标识来使用。一个 [Object] 实例只与自身相等。

## 静态方法

### hash

```dart
int hash(
  Object? object1,
  Object? object2, [
  Object? object3 = sentinelValue,
  Object? object4 = sentinelValue,
  Object? object5 = sentinelValue,
  Object? object6 = sentinelValue,
  Object? object7 = sentinelValue,
  Object? object8 = sentinelValue,
  Object? object9 = sentinelValue,
  Object? object10 = sentinelValue,
  Object? object11 = sentinelValue,
  Object? object12 = sentinelValue,
  Object? object13 = sentinelValue,
  Object? object14 = sentinelValue,
  Object? object15 = sentinelValue,
  Object? object16 = sentinelValue,
  Object? object17 = sentinelValue,
  Object? object18 = sentinelValue,
  Object? object19 = sentinelValue,
  Object? object20 = sentinelValue,
])
```

为多个对象创建组合哈希码。

哈希码的计算会考虑所有实际提供的参数，即使它们是 `null`，具体做法是对每个参数的 [Object.hashCode] 进行数值组合。

示例：

```dart
class SomeObject {
  final Object a, b, c;
  SomeObject(this.a, this.b, this.c);
  bool operator ==(Object other) =>
      other is SomeObject && a == other.a && b == other.b && c == other.c;
  int get hashCode => Object.hash(a, b, c);
}
```

在单次程序执行期间，如果使用相同的参数多次调用此函数，计算出的值将保持一致。

此函数生成的哈希值 _不_ 保证在同一程序的不同运行之间，或在同一程序不同隔离区（isolate）中运行的代码之间保持稳定。所使用的具体算法可能因平台不同而不同，也可能因平台库版本不同而不同，还可能取决于每次程序执行时会变化的值。

当使用一个按相同顺序包含此函数实际参数的集合调用 [hashAll] 函数时，其结果与此函数相同。

### hashAll

```dart
int hashAll(Iterable<Object?> objects)
```

为一系列对象创建组合哈希码。

哈希码的计算会考虑 [objects] 中的元素，即使它们是 `null`，具体做法是按迭代顺序对每个元素的 [Object.hashCode] 进行数值组合。

`hashAll([o])` 的结果并不等于 `o.hashCode`。

示例：

```dart
class SomeObject {
  final List<String> path;
  SomeObject(this.path);
  bool operator ==(Object other) {
    if (other is SomeObject) {
      if (path.length != other.path.length) return false;
      for (int i = 0; i < path.length; i++) {
        if (path[i] != other.path[i]) return false;
      }
      return true;
    }
    return false;
  }

  int get hashCode => Object.hashAll(path);
}
```

在单次程序执行期间，如果再次使用一组具有相同哈希码且顺序相同的对象调用此函数，计算出的值将保持一致。

此函数生成的哈希值 _不_ 保证在同一程序的不同运行之间，或在同一程序不同隔离区（isolate）中运行的代码之间保持稳定。所使用的具体算法可能因平台不同而不同，也可能因平台库版本不同而不同，还可能取决于每次程序执行时会变化的值。

### hashAllUnordered

```dart
int hashAllUnordered(Iterable<Object?> objects)
```

为一组对象创建组合哈希码。

哈希码的计算会考虑 [objects] 中的元素，即使它们是 `null`，具体做法是以与顺序无关的方式对每个元素的 [Object.hashCode] 进行数值组合。

`hashAllUnordered({o})` 的结果并不等于 `o.hashCode`。

示例：

```dart
bool setEquals<T>(Set<T> set1, Set<T> set2) {
  var hashCode1 = Object.hashAllUnordered(set1);
  var hashCode2 = Object.hashAllUnordered(set2);
  if (hashCode1 != hashCode2) return false;
  // Compare elements ...
}
```

在单次程序执行期间，如果再次使用一组具有相同哈希码的对象调用此函数，即使这些对象顺序不同，计算出的值也将保持一致。

此函数生成的哈希值 _不_ 保证在同一程序的不同运行之间保持稳定。所使用的具体算法可能因平台不同而不同，也可能因平台库版本不同而不同，还可能取决于每次程序执行时会变化的值。

## 实例属性

### hashCode

no setter
此对象的哈希码。

哈希码是一个单一整数，表示会影响 [operator ==] 比较结果的对象状态。

所有对象都有哈希码。[Object] 实现的默认哈希码仅表示对象的标识，这与默认的 [operator ==] 实现仅在对象为同一对象时才判定相等的方式一致（参见 [identityHashCode]）。

如果重写 [operator ==] 以改用对象状态进行判断，则哈希码也必须相应更改以体现该状态，否则该对象将无法用于像默认的 [Set] 和 [Map] 实现这样基于哈希的数据结构中。

对于根据 [operator ==] 判断为相等的对象，其哈希码必须相同。对象的哈希码只应在对象发生会影响相等性的变化时才改变。除此之外，对哈希码没有其他要求：它们不需要在同一程序的不同执行之间保持一致，也没有分布上的保证。

允许不相等的对象具有相同的哈希码。技术上甚至允许所有实例都具有相同的哈希码，但如果冲突发生得过于频繁，可能会降低 [HashSet] 或 [HashMap] 等基于哈希的数据结构的效率。

如果子类重写了 [hashCode]，也应同时重写 [operator ==] 运算符，以保持一致性。

### runtimeType

no setter
表示该对象运行时类型的对象。

## 实例方法

### noSuchMethod

```dart
dynamic noSuchMethod(Invocation invocation)
```

在访问不存在的方法或属性时被调用。

动态成员调用可能尝试调用接收对象上不存在的成员。示例：

```dart
dynamic object = 1;
object.add(42); // Statically allowed, run-time error
```

这段无效代码会以表示 `.add(42)` 调用及其参数的 [Invocation] 为参数，调用整数 `1` 的 `noSuchMethod` 方法（该调用随后会抛出异常）。

类可以重写 [noSuchMethod]，为此类无效的动态调用提供自定义行为。

具有非默认 [noSuchMethod] 实现的类，也可以省略其接口中某些成员的实现。示例：

```dart
class MockList<T> implements List<T> {
  noSuchMethod(Invocation invocation) {
    log(invocation);
    super.noSuchMethod(invocation); // Will throw.
  }
}
void main() {
  MockList().add(42);
}
```

尽管 `MockList` 类没有为 `List` 接口的任何方法提供具体实现，这段代码在编译时也不会产生任何警告或错误。对 `List` 方法的调用会被转发给 `noSuchMethod`，因此这段代码会 `log` 一条类似 `Invocation.method(#add, [42])` 的调用记录，然后抛出异常。

如果 `noSuchMethod` 返回了一个值，该值就会成为原始调用的结果。如果该值的类型不是原始调用可以返回的类型，则会在调用处发生类型错误。

默认行为是抛出 [NoSuchMethodError]。

### toString

```dart
String toString()
```

此对象的字符串表示形式。

有些类具有默认的文本表示形式，通常还搭配一个静态的 `parse` 函数（如 [int.parse]）。这些类会将该文本表示形式作为其字符串表示。

其他类没有程序会关心的、有实际意义的文本表示形式。这类类通常会重写 `toString`，以便在检查对象时提供有用的信息，主要用于调试或日志记录。

## 操作符

### ==

```dart
bool operator ==(Object other)
```

相等运算符。

对于所有 [Object]，默认行为是仅当此对象与 [other] 是同一个对象时才返回 true。

重写此方法可以为一个类指定不同的相等关系。重写后的方法仍必须是一种等价关系，也就是说，它必须满足：

- 完全性：对所有参数都必须返回一个布尔值，不应抛出异常。

- 自反性：对所有对象 `o`，`o == o` 必须为 true。

- 对称性：对所有对象 `o1` 和 `o2`，`o1 == o2` 和 `o2 == o1` 必须要么同时为 true，要么同时为 false。

- 传递性：对所有对象 `o1`、`o2` 和 `o3`，如果 `o1 == o2` 和 `o2 == o3` 均为 true，则 `o1 == o3` 也必须为 true。

该方法还应随时间保持一致，因此两个对象是否相等，应仅在其中至少一个对象被修改时才发生变化。

如果子类重写了相等运算符，也应同时重写 [hashCode] 方法，以保持一致性。
