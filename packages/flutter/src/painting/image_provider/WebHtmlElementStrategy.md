---
title: WebHtmlElementStrategy
slug: WebHtmlElementStrategy-enum
---

[Image.network] 和 [NetworkImage] 用于决定是否在平台视图所包含的 HTML 元素中显示图片（而非获取字节数据）的策略。

更多关于其影响的说明，请参阅 [Image.network]。

此选项仅在 Web 平台上生效。其他平台始终通过获取字节数据来显示网络图片。

## 枚举值

### never

仅通过获取字节数据来显示图片，如果获取过程中出现错误，则报告错误。

### fallback

优先通过获取字节数据来显示图片，当无法获取字节数据时，回退到使用 HTML 元素。

只有当 `headers` 为空且获取过程中出现错误时，此策略才会使用 HTML 元素。如果两种方式都不起作用，仍可能报告错误。

### prefer

优先使用 HTML 元素来显示图片，当 HTML 元素不起作用时，回退到获取字节数据。

由于 HTML 元素不支持请求头，因此只有当 `headers` 不为空时，此策略才会获取字节数据。如果两种方式都不起作用，仍可能报告错误。
