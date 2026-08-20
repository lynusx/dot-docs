---
title: Converter
slug: Converter-class
---

[Converter] 用于将数据从一种表示形式转换为另一种表示形式。

除 [convert] 之外，[Converter] 类为其他所有方法都提供了默认实现。

## 静态方法

### castFrom

```dart
Converter<TS, TT> castFrom(Converter<SS, ST> source)
```

将 [source] 适配为 `Converter<TS, TT>`。

这使得 [source] 能够以新类型使用，但在运行时它必须同时满足新类型与原始类型的要求。

转换的输入必须同时是 [SS] 和 [TS]，而 [source] 针对这些输入生成的输出也必须同时是 [ST] 和 [TT]。

## 实例方法

### cast

```dart
Converter<RS, RT> cast()
```

提供此流转换器的一个 `Converter<RS, RT>` 视图。

生成的转换器会在运行时检查所有转换输入是否确实是 [S] 的实例，并检查此转换器生成的所有转换输出是否确实是 [RT] 的实例。

### convert

```dart
T convert(S input)
```

转换 [input] 并返回转换结果。

### fuse

```dart
Converter<S, TT> fuse(Converter<T, TT> other)
```

将 `this` 与 [other] 融合。

使用融合后的转换器进行编码，等价于先用 `this` 转换，再用 `other` 转换。

### startChunkedConversion

```dart
Sink<S> startChunkedConversion(Sink<T> sink)
```

开始一次分块转换。

返回的 sink 用作长时间运行转换的输入，传入的 [sink] 用作输出。
