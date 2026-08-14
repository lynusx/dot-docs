---
title: kFlutterMemoryAllocationsEnabled
slug: kFlutterMemoryAllocationsEnabled-variable
---

如果为 true，Flutter 对象会分发内存分配事件。

默认情况下，该常量在调试模式下为 true，在性能分析模式和发布模式下为 false。如需在发布模式下启用分发，请传入编译标志 `--dart-define=flutter.memory_allocations=true`。
