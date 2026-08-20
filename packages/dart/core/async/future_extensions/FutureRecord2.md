---
title: FutureRecord2
slug: FutureRecord2-extension
---

对一个 Future 记录（record）执行并行操作。

{@template record-parallel-wait}
并行等待多个 Future。

等待此记录中的所有 Future。如果所有 Future 都成功完成，则返回一个包含各值的记录。

当所有 Future 都完成时，返回的 Future 才会完成。如果其中任何一个 Future 未完成，返回的 Future 也不会完成。

如果部分 Future 以错误完成，则返回的 Future 会以 [ParallelWaitError] 完成。[ParallelWaitError.values] 是一个记录，包含成功完成的 Future 的值，出错的 Future 对应位置为 `null`。[ParallelWaitError.errors] 是形状相同的记录，成功完成的 Future 对应位置为 `null` 值，以错误完成的 Future 对应位置为携带该错误的 [AsyncError]。
{@endtemplate}

## 实例属性

### wait

no setter
{@macro record-parallel-wait}
