---
title: Exception
slug: Exception-class
---

由所有核心库异常实现的标记接口。

[Exception] 用于向用户传达失败信息，以便通过编程方式处理该错误。它应当被捕获，并应包含有用的数据字段。

不建议在库代码中直接用 `Exception("message")` 创建 [Exception] 实例，因为这样无法为用户提供可精确捕获的类型。在测试或开发阶段使用此类的实例则是合理的。

对于不打算被捕获的失败情况，请使用 [Error] 及其子类。
