---
title: debugNetworkImageHttpClientProvider
slug: debugNetworkImageHttpClientProvider-variable
---

在调试构建中，[NetworkImage] 用来获取其 [HttpClient] 的提供者。

如果未设置此值，[NetworkImage] 将使用其内部自行管理的 [HttpClient]。

测试时可以覆盖此设置，以确保每个测试都获得一个不受其他测试影响的模拟客户端。

在非调试构建中，此值会被忽略。
