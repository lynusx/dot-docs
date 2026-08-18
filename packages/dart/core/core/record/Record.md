---
title: Record
slug: Record-class
---

一个记录值。

`Record` 类是所有 _记录类型（record types）_ 的超类型，但它本身并不是任何对象实例的运行时类型（它是一个抽象类）。所有实现了 `Record` 的对象，其运行时类型都是某个记录类型。

一个记录值由某个记录类型描述，由若干字段组成，每个字段要么是位置字段，要么是命名字段。

记录值和记录类型的书写方式，与参数列表以及简化的函数类型参数列表类似（不允许也不需要使用 `required` 修饰符，因为记录字段永远不是可选的）。示例：

```dart
(int, String, {bool isValid}) triple = (1, "one", isValid: true);
```

在语法上类似于：

```dart
typedef F = void Function(int, String, {bool isValid});
void callIt(F f) => f(1, "one", isValid: true);
```

每个记录和记录类型都有一个 _形状（shape）_，由位置字段的数量和命名字段的名称决定。例如：

```dart continued
(double value, String name, {String isValid}) another = (
     3.14, "Pi", isValid: "real");
```

这是另一个具有相同 _形状_（两个位置字段、一个名为 `isValid` 的命名字段）但类型不同的记录声明。写在位置字段上的名称完全是出于文档说明的目的，对程序没有任何影响（这与函数类型中位置参数上的名称一样，例如 `typedef F = int Function(int value);`，其中标识符 `value` 没有任何实际作用）。

记录值主要通过模式（pattern）进行解构，例如：

```dart continued
switch (triple) {
  case (int value, String name, isValid: bool ok): // ....
}
```

各个字段也可以通过命名的获取器访问：位置字段使用 `$1`、`$2` 等，命名字段则直接使用其名称本身。

```dart continued
int value = triple.$1;
String name = triple.$2;
bool ok = triple.isValid;
```

因此，有些标识符不能用作命名字段的名称：

- `Object` 成员的名称：`hashCode`、`runtimeType`、`toString` 和 `noSuchMethod`。
- 同一记录中某个位置获取器的名称，因此 `(0, $1: 0)` 是无效的，但 `(0, $2: 0)` 是有效的，因为在 _该_ 记录形状中不存在获取器为 `$2` 的位置字段。（这样写仍然会造成混淆，实践中应避免。）
- 此外，不允许使用以下划线 `_` 开头的名称。字段名不能是库私有的。

记录对象的运行时类型是一个记录类型，因此它是 [Record] 的子类型，并传递地是 [Object] 及其超类型的子类型。

记录值不具有持久的 [identical] 行为。对某个记录对象的引用，在 _任何时候_ 都可能变为对另一个具有相同形状和字段值的记录对象的引用。

除此之外，一个记录类型只能是另一个具有相同形状的记录类型的子类型，且仅当前一个记录类型的字段类型是另一个记录类型对应字段类型的子类型时才成立。也就是说，`(int, String, {bool isValid})` 是 `(num, String, {Object isValid})` 的子类型，因为它们具有相同的形状，且各字段类型逐一构成子类型关系。形状不同的记录类型彼此之间没有关联。

## 实例属性

### hashCode

no setter
与 `==` 兼容的哈希码。

由于 [operator==] 是根据记录各字段值的 `==` 运算符定义的，哈希码同样基于各字段值的 [Object.hashCode] 计算得出。

不保证以何种顺序访问字段值的 `hashCode`。这些值如何组合也未作规定，只保证在单次程序执行过程中保持一致。

### runtimeType

no setter
表示记录运行时类型的 `Type` 对象。

记录的运行时类型由该记录的 _形状_（位置字段的数量和命名字段的名称）以及每个字段的运行时类型共同定义。（记录的运行时类型不依赖于其字段值的 `runtimeType` 获取器，该获取器可能已重写了 [Object.runtimeType]。）

记录类型的 `Type` 对象只与另一个记录类型的 `Type` 对象相等，且仅当另一个记录类型具有相同的形状，且对应字段具有相同的类型时才成立。

## 实例方法

### toString

```dart
String toString()
```

创建该记录的字符串表示形式。

该字符串表示仅用于调试，在开发模式和生产模式之间可能有所不同。生产模式下不保证任何固定格式。

在开发模式下，该字符串会尽量表现为一个用括号包裹、以逗号分隔的字段表示列表，其中位置字段的表示是该值的 `toString`，命名字段（名为 `someName`）的表示则是 `someName:` 后跟该值的 `toString`。

## 操作符

### ==

```dart
bool operator ==(Object other)
```

检查 [other] 是否与此记录具有相同的形状，且各字段相等。

一个记录只与另一个具有相同 _形状_ 的记录相等，并且仅当每个字段的值按其 `==` 判断都与 [other] 对应字段的值相等时才成立。

不保证以何种顺序检查字段值的相等性，也未规定在找到不相等的对应字段后是否继续检查其余字段。甚至不保证该顺序在单次程序执行中保持一致。

与往常一样，对于破坏相等性约定的对象（例如与自身不相等的 [double.nan]）需要格外小心。例如：

```dart
var pair = ("a", double.nan);
if (pair != pair) print("Oops");
```

这段代码会打印 "Oops"，因为 `pair == pair` 被定义为等价于 `"a" == "a" & double.nan == double.nan`，而后者为 false。
