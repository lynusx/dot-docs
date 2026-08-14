---
title: SpringType
slug: SpringType-enum
---

[SpringSimulation] 用于模拟弹簧的解的种类。

参阅 [SpringSimulation.type]。

## 枚举值

### criticallyDamped

不会弹跳，并以最短时间返回静止位置的弹簧（临界阻尼）。

### underDamped

会弹跳的弹簧（欠阻尼）。

### overDamped

不会弹跳，但返回静止位置所需时间比 [criticallyDamped] 更长的弹簧（过阻尼）。
