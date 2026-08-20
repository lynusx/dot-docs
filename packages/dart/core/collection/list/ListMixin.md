---
title: ListMixin
slug: ListMixin-typedef
---

```dart
typedef ListMixin<E> = ListBase<E>
```

[List] 类的基础混入实现。

`ListMixin` 可作为混入使用，让一个类实现 `List` 接口。

此混入仅使用 `length` 和 `operator[]` 成员实现所有读取操作，并使用这些成员及 `add`、`length=`、`operator[]=` 实现写入操作。使用此混入的类应实现这五个操作。

**注意**：出于向后兼容的原因，`add` 提供了一个默认实现，但该实现只对元素类型可为空的列表有效。对于元素类型不可为空的列表，必须实现 `add` 方法。

**注意**：如果只是将 `length` 和 `[]` 这四个读写操作转发给一个普通的可增长 [List]（如通过 `[]` 字面量创建的列表），`ListMixin` 的 `add` 和 `addAll` 操作的性能会非常差。这些操作的实现方式是每次 `add` 都把列表长度增加一，而反复增加可增长列表的长度并不高效。要避免这种情况，可以重写 `add` 和 `addAll`，让它们也直接转发给该可增长列表；或者如果可行的话，改用 `package:collection/collection.dart` 中的 `DelegatingList`，而不是 `ListMixin`。
