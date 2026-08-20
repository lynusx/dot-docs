---
title: ZoneDelegate
slug: ZoneDelegate-class
---

父 zone 的一个适配视图。

此类允许某个 zone 方法的实现在保留发起 zone 相关信息的同时，调用父 zone 上的方法。

自定义 zone（通过 [Zone.fork] 或 [runZoned] 创建）可以提供 zone 大多数方法的实现。这与在 [Zone] 上重写方法类似，区别在于这种机制不需要子类化。

一个自定义 zone 函数（通过 [ZoneSpecification] 提供）通常会记录或包装其参数，然后使用提供的 [ZoneDelegate] 将操作委托给其父 zone。

虽然 zone 可以（通过 [Zone.parent]）访问其父 zone，但建议改为调用提供的父级委托上的方法，原因有二：一是委托方法接受一个额外的 `zone` 参数，即发起该操作所在的 zone；二是委托调用效率更高，因为该实现知道如何跳过那些只会向自己父级转发的 zone。
