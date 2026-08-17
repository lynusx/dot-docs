---
title: debugPrintMarkNeedsLayoutStacks
slug: debugPrintMarkNeedsLayoutStacks-variable
---

记录将渲染对象标记为需要布局的调用堆栈。

为保持理智，此选项只会记录对象被添加到需要布局的节点列表这一情形下的堆栈跟踪。这样可以避免在单次 [RenderObject.markNeedsLayout] 调用沿树向上传播时打印多条冗余的堆栈跟踪。
