---
title: TextOverflow
slug: TextOverflow-enum
---

溢出文本应当如何处理。

[TextOverflow] 可以分别通过 [Text] 和 [RichText] 的 [Text.overflow] 和 [RichText.overflow] 属性传入。

## 枚举值

### clip

裁剪溢出的文本，使其适应容器。

### fade

将溢出的文本渐隐为透明。

### ellipsis

使用省略号表示文本已发生溢出。

### visible

在容器外部渲染溢出的文本。
