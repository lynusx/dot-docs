---
title: RestorableListenable
slug: RestorableListenable-class
---

一个用于创建存储和恢复 [Listenable] 的 [RestorableProperty] 的基类。

此类可用于为 [Listenable] 实现一个 [RestorableProperty]：每当 [Listenable] 通知其监听器时，该属性存储在恢复数据中的信息就需要随之更新。

该属性所注册的 [RestorationMixin] 会在被包装的 [Listenable] 通知其监听器时调用 [toPrimitives]，以更新该属性存储在恢复数据中的信息。

## 实例属性

### value

无设置器（no setter）
存储在此属性中的 [Listenable]。

[Listenable] 当前值的表示会被存储在恢复数据中。在状态恢复过程中，此获取器返回的 [Listenable] 会被恢复为收集该属性所依据的恢复数据时它所处的状态。

只有在该属性通过调用 [RestorationMixin.registerForRestoration] 向 [RestorationMixin] 注册之后，才能访问 [value]。
