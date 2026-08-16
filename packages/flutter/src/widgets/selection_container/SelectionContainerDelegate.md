---
title: SelectionContainerDelegate
slug: SelectionContainerDelegate-class
---

一个用于为 [SelectionContainer] 处理 [SelectionEvent] 的委托（delegate）。

该委托需要实现 [SelectionRegistrar]，以便在 [SelectionContainer] 子树中注册 [Selectable]。

## 实例属性

### containerSize

无 setter
获取该委托所对应 [SelectionContainer] 的大小。

只能在 [SelectionContainer] 完成布局后调用。

### hasSize

无 setter
[SelectionContainer] 是否已经完成布局并拥有了大小。

另请参阅：

- [RenderBox.hasSize]，该方法内部使用了它。

## 实例方法

### getTransformFrom

```dart
Matrix4 getTransformFrom(Selectable child)
```

获取从 [Selectable] 子项到该委托所对应 [SelectionContainer] 的绘制变换（paint transform）。

返回一个矩阵，用于将 [Selectable] 的绘制坐标系映射到 [SelectionContainer] 的坐标系。

只能在 [SelectionContainer] 完成布局后调用。

### getTransformTo

```dart
Matrix4 getTransformTo(RenderObject? ancestor)
```

获取从该委托所对应的 [SelectionContainer] 到 `ancestor` 的绘制变换。

返回一个矩阵，用于将 [SelectionContainer] 的绘制坐标系映射到 `ancestor` 的坐标系。

如果 `ancestor` 为 null，该方法返回一个将本地绘制坐标系映射到 [PipelineOwner.rootNode] 坐标系的矩阵。

只能在 [SelectionContainer] 完成布局后调用。
