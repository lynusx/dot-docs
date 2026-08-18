---
title: ArgumentError
slug: ArgumentError-class
---

当函数收到不可接受的参数时抛出的错误。

方法应记录其接受参数的限制，例如某个整数参数必须非空，某个字符串参数不能为空字符串，或者某个 `dynamic` 类型的参数实际上必须是几种可接受类型之一。

用户应该能够预测哪些参数会导致抛出错误，并避免使用这些参数调用该方法。

在错误中提供不可接受的值几乎总是个好主意，可以帮助用户找出问题所在，因此推荐使用 [ArgumentError.value] 构造函数。只有在因某些原因无法提供该值时，才使用 [ArgumentError.new]。

## 构造函数

### new

```dart
ArgumentError([dynamic message, String? name])
```

创建一个错误，[message] 用于描述参数的问题。

现有代码可能会用 `message` 来保存无效值。如果 `message` 不是 [String]，则会将其视为一个值而非消息。

如果提供了 [name]，它应该是收到无效参数的参数名。

推荐改用 [ArgumentError.value]，这样可以同时保留并记录无效值。

### notNull

```dart
ArgumentError.notNull([String? name])
```

为一个不允许为 `null` 却收到 `null` 的参数创建参数错误。

### value

```dart
ArgumentError.value(value, [String? name, dynamic message])
```

创建一个包含无效值 [value] 的错误。

消息由 [message] 参数（如果提供）后缀 [name] 参数（如果提供）以及该值拼接而成。示例：

```plaintext
Invalid argument (foo): null
```

`name` 应与函数的参数名一致，但如果该函数是实现某个接口的方法，且其参数名与接口不同，使用接口方法的参数名（或直接重命名参数以保持一致）可能更有意义。

## 静态方法

### checkNotNull

```dart
T checkNotNull(T? argument, [String? name])
```

如果 [argument] 为 `null` 则抛出异常。

如果提供了 [name]，会将其用作错误消息中的参数名。

如果 [argument] 非空，则返回该参数。

## 实例属性

### invalidValue

无效值。

### message

描述问题的消息。

### name

无效参数的名称（如果可用）。
