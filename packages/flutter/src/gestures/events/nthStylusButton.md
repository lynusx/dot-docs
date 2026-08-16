---
title: nthStylusButton
slug: nthStylusButton-function
---

```dart
int nthStylusButton(int number)
```

[PointerEvent.buttons] 中对应第 n 个触控笔按钮的比特位。

在 Flutter for mobile 和 desktop 上，`number` 参数最大为 62；在 Flutter for web 上，最大为 32。

有关部分触控笔按钮的语义化名称，请参阅 [kPrimaryStylusButton] 和 [kSecondaryStylusButton]。
