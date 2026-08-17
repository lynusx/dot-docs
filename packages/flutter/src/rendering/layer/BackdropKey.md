---
title: BackdropKey
slug: BackdropKey-class
---

背景键（backdrop key）唯一标识 [BackdropFilterLayer] 采样所依据的背景。

当多个背景滤镜共享同一个键时，Flutter 引擎可以更高效地执行背景操作。

与其直接使用背景键，不如考虑使用 [BackdropGroup] 和 [BackdropFilter.grouped] 构造函数。当使用 `.grouped` 构造函数的子背景滤镜被置于 [BackdropGroup] 的子节点位置时，框架会自动将它们分组。

有关更多信息，请参阅 [BackdropFilter]。

## 构造函数

### new

```dart
BackdropKey()
```

创建一个新的 [BackdropKey]。
