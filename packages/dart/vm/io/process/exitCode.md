---
title: exitCode
slug: exitCode-function
---

### set

```dart
void exitCode(int code)
```

设置 Dart VM 的全局退出码。

该退出码在 Dart VM 中是全局的，任意 isolate 对 exitCode 的最后一次赋值都会决定 Dart VM 正常终止时的退出码。

默认值为 `0`。

有关如何选择退出码取值的更多信息，请参阅 [exit]。

### get

```dart
int exitCode()
```

获取 Dart VM 的全局退出码。

该退出码在 Dart VM 中是全局的，任意 isolate 对 exitCode 的最后一次赋值都会决定 Dart VM 正常终止时的退出码。

有关如何选择退出码取值的更多信息，请参阅 [exit]。
