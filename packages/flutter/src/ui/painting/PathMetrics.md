---
title: PathMetrics
slug: PathMetrics-class
---

一个描述 [Path] 的可迭代的 [PathMetric] 对象集合。

[PathMetrics] 对象通过 [Path.computeMetrics] 方法创建，代表调用当时路径的状态。此后对路径的修改不会影响该 [PathMetrics] 对象。

每个路径度量对应路径的一段，即一个轮廓。

例如，一条由 [Path.lineTo]、[Path.moveTo] 和另一个 [Path.lineTo] 组成的路径会包含两个轮廓，因此由两个 [PathMetric] 对象表示。

此可迭代对象不做记忆化。需要多次遍历该列表，或需要随机访问列表元素的调用方，应对此对象使用 [toList]。
