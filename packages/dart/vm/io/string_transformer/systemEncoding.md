---
title: systemEncoding
slug: systemEncoding-variable
---

当前系统编码。

在 stdin、stdout 和 stderr 上通信时，用于在字节与字符串之间进行转换。

在 Windows 上，转换将使用当前活动的代码页；在所有其他系统上，则始终使用 UTF-8。
