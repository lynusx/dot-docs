---
title: RestorableChangeNotifier
slug: RestorableChangeNotifier-class
---

一个用于创建存储和恢复 [ChangeNotifier] 的 [RestorableProperty] 的基类。

此类可用于为 [ChangeNotifier] 实现一个 [RestorableProperty]：每当 [ChangeNotifier] 通知其监听器时，该属性存储在恢复数据中的信息就需要随之更新。

该属性所注册的 [RestorationMixin] 会在被包装的 [ChangeNotifier] 通知其监听器时调用 [toPrimitives]，以更新该属性存储在恢复数据中的信息。

此外，当该属性本身被释放，或其值被替换为另一个 [ChangeNotifier] 实例时，该属性会释放所包装的 [ChangeNotifier]。
