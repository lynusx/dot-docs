---
title: LockState
slug: LockState-enum
---

决定锁定键的状态如何用于判断是否接受某个快捷键。

## 枚举值

### ignored

锁定键的状态不参与 [SingleActivator.accepts] 结果的判断。

### locked

锁定键必须处于锁定状态才能触发该快捷键。

### unlocked

锁定键必须处于解锁状态才能触发该快捷键。
