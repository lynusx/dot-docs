---
title: debugDisableShadows
slug: debugDisableShadows-variable
---

是否将所有阴影替换为纯色色块。

在编写基准文件测试（golden file test，参阅 [matchesGoldenFile]）时这很有用，因为阴影的渲染结果并不保证在不同版本之间（甚至不同运行之间）逐像素完全一致。

[AutomatedTestWidgetsFlutterBinding] 中将此值设为 true。如果测试更改了此值而没有在测试结束前将其重置，测试将会失败。

设置此值后，无论实际指定的模糊样式是什么，[BoxShadow.toPaint] 都会表现得如同 [BoxShadow.blurStyle] 为 [BlurStyle.normal] 一样。[BoxDecoration] 和 [ShapeDecoration] 对此做了相应的补偿处理，但在其他场景中可能需要显式考虑这一点。

不应在一帧渲染过程中更改此属性（例如在调用 [ShapeBorder.paintInterior] 或 [ShapeBorder.getOuterPath] 期间）；这样做可能导致未定义的效果。
