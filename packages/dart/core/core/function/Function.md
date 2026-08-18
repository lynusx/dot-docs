---
title: Function
slug: Function-class
---

一个函数值。

`Function` 类是所有 _函数类型_ 的超类型，本身不包含任何值。所有实现 `Function` 的对象，其运行时类型都是某个函数类型。

`Function` 类型不携带函数的参数签名或返回类型信息。要表达更精确的函数类型，可使用函数类型语法，即 `Function` 关键字后跟一个参数列表，或一个类型参数列表加一个参数列表，还可以带一个可选的返回类型。

函数类型语法与函数定义的写法类似，只是把函数名替换成了单词 "Function"。

示例：

```dart
String numberToString(int n) => "$n";
String Function(int n) fun = numberToString; // Type annotation
assert(fun is String Function(int)); // Type check.
List<String Function(int)> functions = [fun]; // Type argument.
```

类型 `String Function(int)` 表示的是一个接受一个位置参数（类型为 `int`）并返回 `String` 的函数。

带泛型函数类型的示例：

```dart
T id<T>(T value) => value;
X Function<X>(X) anotherId = id; // Parameter name may be omitted.
int Function(int) intId = id<int>;
```

函数类型可以用在任何允许出现类型的地方，常用于以函数（即"回调"）作为参数的函数。

```dart
void doSomething(String Function(int) callback) {
  print(callback(1));
}
```

函数类型拥有 [Object] 声明的所有成员，因为函数类型是 [Object] 的子类型。

函数类型还有一个 `call` 方法，其签名与函数类型本身相同。调用 `call` 方法的效果与直接调用该函数完全一致。这主要用于对可空的函数值进行条件调用。

```dart
String Function(int) fun = (n) => "$n";
String Function(int) fun2 = fun.call; // Valid.
print(fun2.call(1)); // Prints "1".

String Function(int)? maybeFun = Random().nextBool() ? fun : null;
print(maybeFun?.call(1)); // Prints "1" or "null".
```

[Function] 类型有若干在此 `class` 声明中不可见的特殊功能。

`Function` 类型本身允许任何函数赋值给它，因为它是任意函数类型的超类型，但它不规定该函数应如何被调用。

不过，静态类型为 `Function` 的值 _仍然_ 可以像函数一样被调用。

```dart
Function f = (int x) => "$x";
print(f(1)); // Prints "1".

f("not", "one", "int"); // Throws! No static warning.
```

这种调用是一次 _动态_ 调用，其效果与该函数值被静态标注为 [dynamic] 时完全一致，其不安全程度也与其他任何动态调用相同。运行时会执行检查，以确保参数列表与该函数的形参匹配，若不匹配，调用将以 [Error] 失败。此类调用没有静态类型检查，任何参数列表都会被接受，并在运行时进行检查。

正如每个函数类型都有一个类型与自身相同的 `call` 方法一样，`Function` 类型也有一个特殊的 `call` 成员，其行为如同一个函数类型为 `Function` 的方法（这在常规 Dart 代码中是无法表达的方法签名）。

```dart
Function fun = (int x) => "$x";

var fun2 = fun.call; // Inferred type of `fun2` is `Function`.

print(fun2.call(1)); // Prints "1";

Function? maybeFun = Random().nextBool() ? fun : null;
print(maybeFun?.call(1)); // Prints "1" or "null".
```

## 静态方法

### apply

```dart
apply(
  Function function,
  List<dynamic>? positionalArguments, [
  Map<Symbol, dynamic>? namedArguments,
])
```

用指定的参数动态调用 [function]。

其行为等同于用与 [positionalArguments] 元素对应的位置参数、以及与 [namedArguments] 元素对应的命名参数，动态调用 [function]。

如果 [function] 期望不同的参数，也会给出同样的错误。

示例：

```dart
void printWineDetails(int vintage, {String? country, String? name}) {
  print('Name: $name, Country: $country, Vintage: $vintage');
}

void main() {
  Function.apply(
      printWineDetails, [2018], {#country: 'USA', #name: 'Dominus Estate'});
}

// Output of the example is:
// Name: Dominus Estate, Country: USA, Vintage: 2018
```

如果 [positionalArguments] 为 null，则视为空列表。如果 [namedArguments] 被省略或为 null，则视为空映射。

```dart
void helloWorld() {
  print('Hello world!');
}

void main() {
  Function.apply(helloWorld, null);
}
// Output of the example is:
// Hello world!
```

## 实例属性

### hashCode

no setter
与 `operator==` 兼容的哈希码值。

## 操作符

### ==

```dart
bool operator ==(Object other)
```

检测另一个对象是否与此函数相等。

函数对象只与其他函数对象（满足 `object is Function` 的对象）相等，绝不会与非函数对象相等。

某些函数对象会被 `==` 视为相等，因为它们被识别为代表"同一个函数"：

- 它们是同一个对象。静态函数和顶层函数在作为值使用时是编译期常量，因此两次引用同一个函数总会得到同一个对象；在同一作用域内两次引用同一个局部函数声明也是如此。

  ```dart
  void main() {
    assert(identical(print, print));
    int add(int x, int y) => x + y;
    assert(identical(add, add));
  }
  ```

- 它们是从同一个对象中提取出的同一个成员方法。反复将同一个对象的同一个实例方法提取（"撕下"，tearing off）为函数值，得到的函数值是相等的，但不一定是同一个（identical）。

  ```dart
  var o = Object();
  assert(o.toString == o.toString);
  ```

- 用 _相同_ 类型实例化相等的泛型函数会得到相等的结果。

  ```dart
  T id<T>(T value) => value;
  assert(id<int> == id<int>);
  ```

（如果该函数是常量，且类型参数在编译期已知，那么结果也可能是同一个对象。）

不保证也不要求函数字面量的多次求值会产生相同或相等的函数对象。例如：

```dart
var functions = <Function>[];
for (var i = 0; i < 2; i++) {
  functions.add((x) => x);
}
print(identical(functions[0], functions[1])); // 'true' or 'false'
print(functions[0] == functions[1]); // 'true' or 'false'
```

如果两个不同的值是同一个对象，它们必定相等。

如果两个函数值相等，那么可以保证它们在所有参数下的行为都不可区分。

如果两个函数值行为不同，它们绝不会相等或是同一个对象。

不要求函数表达式的值具有特定的相等性或同一性，其原因是为了允许编译器优化。如果一个函数表达式不依赖于周围的变量，实现就可以在多次求值之间安全地共享。例如：

```dart
List<int> ints = [6, 2, 5, 1, 4, 3];
ints.sort((x, y) => x - y);
print(ints);
```

编译器可以把闭包 `(x, y) => x - y` 转换成一个顶层函数。
