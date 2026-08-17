---
title: RenderIndexedSemantics
slug: RenderIndexedSemantics-class
---

一个使用索引标注语义信息的渲染对象。

某些组件会自动提供子组件索引，用于构建语义信息。例如，[ScrollView] 使用第一个可见子组件语义节点的索引来确定 [SemanticsConfiguration.scrollIndex]。

另请参阅：

- [CustomScrollView]，可了解滚动语义的相关说明。

## 构造函数

### new

```dart
RenderIndexedSemantics({RenderBox? child, required int index})
```

创建一个使用索引标注子组件语义信息的渲染对象。

## 实例属性

### index

无设置器
用于标注子组件语义信息的索引。
