---
title: DefaultAsset
slug: DefaultAsset-class
---

用于指定当前库默认资源 ID（asset ID）的注解。

该注解仅适用于 `library` 声明。

编译器和/或运行时会提供一个从 _资源 ID（asset ID）_ 到原生库的绑定，这一绑定取决于目标平台和架构。编译器/运行时可以据此解析针对该原生库的标识符（符号），查找原生函数实现，这些实现随后被用作 `external` Dart 函数声明的实现。

如果将此注解用于 `library` 声明，那么该库中所有带有 [Native] 注解的外部函数都会使用指定的资源 [id] 进行原生函数解析（除非被 [Native.assetId] 覆盖）。

如果未提供 [DefaultAsset] 注解，当前库的 URI 就是带有 [Native] 注解的外部函数的默认资源 ID。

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

以上两个示例是等价的。

在可行的情况下，建议使用库的 URI 作为资源名称。

注意：这是一个实验性功能，未来可能会发生变化。

## 实例属性

### id

此库中 [Native] 外部函数使用的默认资源名称。
