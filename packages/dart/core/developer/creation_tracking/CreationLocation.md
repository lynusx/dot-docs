---
title: CreationLocation
slug: CreationLocation-class
---

保存对象被创建时的源代码位置，前提是其所属类被标注了 `@pragma('track-creation-locations')`。

当某个类定义被标注了 `@pragma('track-creation-locations')` 后，Dart 编译器会将该类或其任意子类构造函数的调用位置注入到调用点，并存储在所创建的对象中。

可以通过调用 [CreationLocation.of] 并传入该对象作为参数，来读取此类对象的位置信息。

## 示例

```dart
import 'dart:developer';

// 标记此类及其任意子类，使其构造函数调用位置受到追踪。
@pragma('track-creation-locations')
class TargetClass {
  TargetClass();
}

void main() {
  // 该构造函数调用的源代码位置会被注入到对象中。
  final instance = TargetClass();

  final location = CreationLocation.of(instance);
  print(location); // 将打印当前文件路径、第 11 行、第 20 列
}
```

## 局限性

该编译器转换依赖于向目标类的构造函数注入一个命名参数。由于 Dart 语义不允许一个函数同时拥有可选位置参数和命名参数，因此该转换**会静默跳过**任何声明了可选位置参数的构造函数。对构造函数被跳过的对象调用 [CreationLocation.of] 将返回 `null`。

## 静态方法

### of

```dart
CreationLocation? of(Object? object)
```

返回 [object] 的创建位置。

传入的对象必须是某个标注了 `@pragma('track-creation-locations')` 的类的实例。

## 实例属性

### column

从 1 开始计数的列号。

### file

该位置所在的文件路径。

### line

从 1 开始计数的行号。

### name

该位置对应参数或函数的可选名称。

## 实例方法

### toJsonMap

```dart
Map<String, Object?> toJsonMap()
```

此位置的 JSON 表示形式。
