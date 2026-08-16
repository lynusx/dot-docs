---
title: ParentDataElement
slug: ParentDataElement-class
---

以 [ParentDataWidget] 作为其配置的 [Element]。

## 构造函数

### new

```dart
ParentDataElement(Widget widget)
```

创建一个以给定组件作为其配置的元素。

## 实例属性

### debugParentDataType

无设置方法
返回此元素所配置的 [ParentData] 的 [Type]。

仅在 debug 模式下可用。在 profile 和 release 模式下会抛出异常。

## 实例方法

### applyWidgetOutOfTurn

```dart
void applyWidgetOutOfTurn(ParentDataWidget<T> newWidget)
```

在给定组件上调用 [ParentDataWidget.applyParentData]，并传入此元素最终负责其父数据的那个 [RenderObject]。

这样可以在不触发构建的情况下修改渲染对象的 [RenderObject.parentData]。一般不建议这样做，但在以下场景中是合理的：

- 构建和布局正在进行中，但相关的 [ParentData] 不影响布局，且要应用的值在构建和布局之前无法确定（例如它依赖于某个子孙的布局结果）。

- 绘制正在进行中，但相关的 [ParentData] 既不影响布局也不影响绘制，且要应用的值在绘制之前无法确定（例如它依赖于合成阶段）。

无论哪种情况，都预期下一次构建会让此元素使用给定的新组件（或数据等价的组件）进行配置。

只有 [ParentDataWidget.debugCanApplyOutOfTurn] 返回 true 的 [ParentDataWidget] 才能以这种方式应用。

新组件必须与当前组件拥有相同的子组件。

一个使用示例是 [AutomaticKeepAlive] 组件：如果它在某个子孙组件构建期间收到一个通知，表明其子组件必须保持存活，它就会不按常规顺序地应用一个 [KeepAlive] 组件。这样做是安全的，因为按定义子组件本来就已经存活，因此这不会改变本帧内父组件的行为。相比专门为了更新 [KeepAlive] 组件而请求额外一帧，这种方式效率更高。
