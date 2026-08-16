---
title: IndexedSemantics
slug: IndexedSemantics-class
---

一个用索引标注子组件语义的组件。

语义索引被 TalkBack/Voiceover 用来播报当前的滚动状态。某些组件（如 [ListView]）会自动为构建语义提供子组件索引。如果可滚动组件的子组件并非全部都贡献语义，用户可能希望手动提供语义索引。

{@tool snippet}

以下示例处理了一个可滚动组件中不贡献语义的间隔组件（spacer）。自动索引会给这些间隔组件也分配一个语义索引，导致滚动播报错误地声明当前有四个可见项。

```dart
ListView(
  addSemanticIndexes: false,
  semanticChildCount: 2,
  children: const <Widget>[
    IndexedSemantics(index: 0, child: Text('First')),
    Spacer(),
    IndexedSemantics(index: 1, child: Text('Second')),
    Spacer(),
  ],
)
```

{@end-tool}

另请参阅：

- [CustomScrollView]，其中有关于索引语义的说明。

## 构造函数

### new

```dart
const IndexedSemantics({Key? key, required int index, Widget? child})
```

创建一个用索引标注其第一个子语义节点的组件。

## 实例属性

### index

用于标注第一个子语义节点的索引。
