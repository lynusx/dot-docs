---
title: KeyboardLockMode
slug: KeyboardLockMode-enum
---

表示键盘的一种锁定模式，例如 [KeyboardLockMode.capsLock]。

锁定模式会根据所选的锁定设置，把键盘上的一些按键锁定为某种特殊的操作模式。每当对应的逻辑按键被按下时，该模式的状态就会切换一次。[KeyboardLockMode] 对象用于查询该模式在键盘上是否已启用。

只支持有限数量的模式，这些模式作为此类的静态成员被枚举出来。禁止手动构造此类。

## 枚举值

### numLock

表示键盘上的数字锁定（number lock）模式。

在支持该模式的系统上，启用数字锁定模式通常会让数字键盘上的按键输入数字，而不是充当上、下、左、右、翻页、结束等功能键。

### scrollLock

表示键盘上的滚动锁定（scrolling lock）模式。

在支持该模式的系统和应用（如电子表格）上，启用滚动锁定模式通常会让方向键滚动文档，而不是移动光标。

### capsLock

表示键盘上的大写字母锁定（capital letters lock）模式。

在支持该模式的系统上，启用大写锁定模式会让字母键输入大写字母，而不是小写字母。

## 实例属性

### logicalKey

触发此锁定模式的逻辑按键。
</content>
