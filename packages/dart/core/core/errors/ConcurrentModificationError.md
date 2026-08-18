---
title: ConcurrentModificationError
slug: ConcurrentModificationError-class
---

在迭代过程中修改集合时发生的错误。

某些集合可能允许在迭代期间进行部分修改，因此每个集合（[Iterable] 或类似的值集合）应声明在迭代期间允许哪些操作。

## 实例属性

### modifiedObject

以不兼容方式被修改的对象。
