---
title: PageStorageKey
slug: PageStorageKey-class
---

一种 [Key]，可用于在组件被销毁后将其状态持久化保存到存储中，并在重新创建时恢复。

每个 key 及其值，加上其他 [PageStorageKey] 组成的祖先链，需要在该组件最近的祖先 [PageStorage] 范围内保持唯一。为了在组件被重新创建时能够找到已保存的值，key 的值不能是那些每次创建组件时其标识（identity）都会发生变化的对象。

另请参阅：

- [PageStorage]，负责管理使用了 [PageStorageKey] 的组件的数据存储。

## 构造函数

### new

```dart
const PageStorageKey(T value)
```

创建一个 [ValueKey]，用于定义 [PageStorage] 的值将保存到何处。
