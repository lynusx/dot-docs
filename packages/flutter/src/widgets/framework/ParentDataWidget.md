---
title: ParentDataWidget
slug: ParentDataWidget-class
---

用于将 [ParentData] 信息挂接到 [RenderObjectWidget] 子组件上的组件的基类。

这可以用来为拥有多个子组件的 [RenderObjectWidget] 提供逐个子组件的配置。例如，[Stack] 使用 [Positioned] 这个父数据组件来定位每个子组件。

一个 [ParentDataWidget] 是针对特定种类的 [ParentData] 的，该类即为 [ParentData] 类型参数 `T`。

{@tool snippet}

这个示例展示了如何构建一个 [ParentDataWidget]，通过为每个子组件指定一个 [Size] 来配置 `FrogJar` 组件的子组件。

```dart
class FrogSize extends ParentDataWidget<FrogJarParentData> {
  const FrogSize({
    super.key,
    required this.size,
    required super.child,
  });

  final Size size;

  @override
  void applyParentData(RenderObject renderObject) {
    final FrogJarParentData parentData = renderObject.parentData! as FrogJarParentData;
    if (parentData.size != size) {
      parentData.size = size;
      final RenderFrogJar targetParent = renderObject.parent! as RenderFrogJar;
      targetParent.markNeedsLayout();
    }
  }

  @override
  Type get debugTypicalAncestorWidgetClass => FrogJar;
}
```

{@end-tool}

另请参阅：

- [RenderObject]：布局算法的超类。
- [RenderObject.parentData]：此类所配置的槽位。
- [ParentData]：将被放入 [RenderObject.parentData] 槽位的数据的超类。[ParentDataWidget] 的类型参数 `T` 就是一个 [ParentData]。
- [RenderObjectWidget]：包装 [RenderObject] 的组件所属的类。
- [StatefulWidget] 与 [State]：用于在生命周期中可以多次以不同方式构建的组件。

## 构造函数

### new

```dart
const ParentDataWidget({Key? key, required Widget child})
```

抽象的 const 构造函数。这个构造函数使子类能够提供 const 构造函数，以便在 const 表达式中使用。

## 实例属性

### debugTypicalAncestorWidgetClass

无设置方法
描述了通常用于设置 [applyParentData] 将要写入的那个 [ParentData] 的 [RenderObjectWidget]。

这仅用于错误信息中，通过 [debugTypicalAncestorWidgetDescription] 告诉用户通常是哪个组件包裹了此 [ParentDataWidget]。

## 实现方式

返回的 Type 应该描述 `RenderObjectWidget` 的一个子类。如果支持多种 Type，可以使用 [debugTypicalAncestorWidgetDescription]，它通常会插入这个值，但也可以被重写以描述多种 Type。

```dart
  @override
  Type get debugTypicalAncestorWidgetClass => FrogJar;
```

如果"典型的"父组件是泛型的（`Foo<T>`），可以考虑指定一个典型的类型实参（例如，如果该类型通常以 `int` 特化，就用 `Foo<int>`），或者指定其上界（例如 `Foo<Object?>`）。

### debugTypicalAncestorWidgetDescription

无设置方法
描述了通常用于设置 [applyParentData] 将要写入的那个 [ParentData] 的 [RenderObjectWidget]。

这仅用于错误信息中，告诉用户通常是哪个组件包裹了此 [ParentDataWidget]。

默认情况下，会以字符串形式返回 [debugTypicalAncestorWidgetClass]。可以重写它以描述多种合法的父组件 Type。

## 实例方法

### applyParentData

```dart
void applyParentData(RenderObject renderObject)
```

将此组件中的数据写入给定渲染对象的父数据中。

每当框架检测到与 [child] 关联的 [RenderObject] 的 [RenderObject.parentData] 已经过时，就会调用这个函数。例如，如果该渲染对象最近才被插入渲染树，其父数据可能与此组件中的数据不一致。

子类应当重写这个函数，将其字段中的数据复制到给定渲染对象的 [RenderObject.parentData] 字段中。可以保证该渲染对象的父级是由类型为 `T` 的组件创建的，这通常意味着这个函数可以假定该渲染对象的父数据对象继承自某个特定的类。

如果这个函数修改的数据会改变父级的布局或绘制，那么这个函数就有责任在父级上适当地调用 [RenderObject.markNeedsLayout] 或 [RenderObject.markNeedsPaint]。

### debugCanApplyOutOfTurn

```dart
bool debugCanApplyOutOfTurn()
```

此组件是否允许使用 [ParentDataElement.applyWidgetOutOfTurn] 方法。

只有当此组件所代表的 [ParentData] 配置不会影响布局或绘制阶段时，才应该返回 true。

另请参阅：

- [ParentDataElement.applyWidgetOutOfTurn]：会在 debug 模式下对此进行验证。

### debugIsValidRenderObject

```dart
bool debugIsValidRenderObject(RenderObject renderObject)
```

检查此组件是否可以将其父数据应用到给定的 `renderObject` 上。

给定 `renderObject` 的 [RenderObject.parentData] 通常是由 [debugTypicalAncestorWidgetClass] 所返回类型的祖先 [RenderObjectWidget] 设置的。

这会在使用相同的 [RenderObject] 调用 [applyParentData] 之前被调用。
