---
title: LookupBoundary
slug: LookupBoundary-class
---

查找边界（lookup boundary）通过其提供的静态查找方法，控制哪些实体对该边界的后代可见。

该边界的静态查找方法与 [BuildContext] 上暴露的同名查找方法功能相对应，可以直接替代使用。与 [BuildContext] 上的方法不同，这些方法不会查找到最近的 [LookupBoundary] 之外的任何祖先实体。树的根节点是一个隐式的查找边界。

{@tool snippet}
在下面的示例中，[LookupBoundary.findAncestorWidgetOfExactType] 调用返回 null，因为 [LookupBoundary]“隐藏”了 `MyWidget`，使其对被查询的 [BuildContext] 不可见。

```dart
MyWidget(
  child: LookupBoundary(
    child: Builder(
      builder: (BuildContext context) {
        MyWidget? widget = LookupBoundary.findAncestorWidgetOfExactType<MyWidget>(context);
        return Text('$widget'); // "null"
      },
    ),
  ),
)
```

{@end-tool}

[LookupBoundary] 只会影响该边界上定义的静态查找方法的行为，不会影响 [BuildContext] 上定义的查找方法的行为。

直接实例化 [LookupBoundary] 的情况很少见。它们通常被插入到渲染树（render tree）与元素树（element tree）出现分歧的位置，而这种情况相当罕见。这类异常是由 [RenderObjectElement] 造成的：它们没有把自己的 [RenderObject] 挂载到最近的祖先 [RenderObjectElement] 上，例如因为它们自行引导了一棵独立的渲染树。这种行为打破了部分组件（widget）对渲染树结构的假设：这些组件可能会尝试向上访问某个祖先组件，并假定其关联的 [RenderObject] 同样是祖先关系，但由于上述异常，实际情况可能并非如此。在两棵树出现分歧的位置，可以使用 [LookupBoundary] 将该祖先对查询组件隐藏起来。例如，[ViewAnchor] 会把它的 [ViewAnchor.view] 子组件包裹在 [LookupBoundary] 中，因为该组件子树产生的 [RenderObject] 并未挂载到 [ViewAnchor] 自身所属的渲染树上。

举例来说，[Material.of] 依赖查找边界，将 [Material] 组件对某些后代按钮组件隐藏起来。按钮会向上查找其 [Material] 祖先，以便在其关联的渲染对象上绘制水波纹效果。只有当按钮的渲染对象是 [Material] 渲染对象的后代时，才能产生预期效果。如果由于上述异常导致元素树与渲染树不同步，情况可能并非如此。为了避免出现错误的视觉效果，[Material] 依赖查找边界，将自身对存在此类异常的子树中的后代隐藏起来。这些子树预期会引入自己的 [Material] 组件，供其中的按钮使用，从而无需跨越查找边界。

## 构造函数

### new

```dart
const LookupBoundary({Key? key, required Widget child})
```

创建一个 [LookupBoundary]。

必须提供一个非空的 [child] 组件。

## 静态方法

### debugIsHidingAncestorRenderObjectOfType

```dart
bool debugIsHidingAncestorRenderObjectOfType(BuildContext context)
```

如果 [LookupBoundary] 隐藏了对提供的 [BuildContext] 而言最近的、带有指定类型 `T` 的 [RenderObject] 的 [RenderObjectWidget]，则返回 true。

该方法在断言（assert）被禁用时会抛出异常。

### debugIsHidingAncestorStateOfType

```dart
bool debugIsHidingAncestorStateOfType(BuildContext context)
```

如果 [LookupBoundary] 隐藏了对提供的 [BuildContext] 而言最近的、带有指定类型 `T` 的 [State] 的 [StatefulWidget]，则返回 true。

该方法在断言被禁用时会抛出异常。

### debugIsHidingAncestorWidgetOfExactType

```dart
bool debugIsHidingAncestorWidgetOfExactType(BuildContext context)
```

如果 [LookupBoundary] 隐藏了对提供的 [BuildContext] 而言最近的、指定类型 `T` 的 [Widget]，则返回 true。

该方法在断言被禁用时会抛出异常。

### dependOnInheritedWidgetOfExactType

```dart
T? dependOnInheritedWidgetOfExactType(
  BuildContext context, {
  Object? aspect,
})
```

在 `context` 当前所处的 [LookupBoundary] 范围内，获取最近的、给定类型 `T` 的组件（该类型必须是某个具体 [InheritedWidget] 子类的类型），并将提供的构建上下文（build `context`）注册到该组件上，这样当该组件发生变化（或引入了同类型的新组件，或该组件被移除）时，构建上下文会被重建，以便获取该组件的新值。

该方法的行为与 [BuildContext.dependOnInheritedWidgetOfExactType] 完全一致，只是它只考虑提供的 [BuildContext] 与其最近的 [LookupBoundary] 祖先之间、指定类型 `T` 的 [InheritedWidget]。位于该 [LookupBoundary] 之外的 [InheritedWidget] 对该方法不可见。树的根节点被视为一个隐式的查找边界。

{@macro flutter.widgets.BuildContext.dependOnInheritedWidgetOfExactType}

### findAncestorRenderObjectOfType

```dart
T? findAncestorRenderObjectOfType(BuildContext context)
```

返回 `context` 当前所处的 [LookupBoundary] 范围内、最近的祖先 [RenderObjectWidget] 组件的 [RenderObject] 对象，该对象须为给定类型 `T` 的实例。

该方法的行为与 [BuildContext.findAncestorRenderObjectOfType] 完全一致，只是它只考虑提供的 [BuildContext] 与其最近的 [LookupBoundary] 祖先之间、指定类型 `T` 的 [RenderObject]。位于该 [LookupBoundary] 之外的 [RenderObject] 对该方法不可见。树的根节点被视为一个隐式的查找边界。

{@macro flutter.widgets.BuildContext.findAncestorRenderObjectOfType}

### findAncestorStateOfType

```dart
T? findAncestorStateOfType(BuildContext context)
```

返回 `context` 当前所处的 [LookupBoundary] 范围内、最近的祖先 [StatefulWidget] 组件的 [State] 对象，该对象须为给定类型 `T` 的实例。

该方法的行为与 [BuildContext.findAncestorWidgetOfExactType] 完全一致，只是它只考虑提供的 [BuildContext] 与其最近的 [LookupBoundary] 祖先之间、指定类型 `T` 的 [State] 对象。位于该 [LookupBoundary] 之外的 [State] 对象对该方法不可见。树的根节点被视为一个隐式的查找边界。

{@macro flutter.widgets.BuildContext.findAncestorStateOfType}

### findAncestorWidgetOfExactType

```dart
T? findAncestorWidgetOfExactType(BuildContext context)
```

返回 `context` 当前所处的 [LookupBoundary] 范围内、给定类型 `T` 的最近祖先组件。

`T` 必须是某个具体 [Widget] 子类的类型。

该方法的行为与 [BuildContext.findAncestorWidgetOfExactType] 完全一致，只是它只考虑提供的 [BuildContext] 与其最近的 [LookupBoundary] 祖先之间、指定类型 `T` 的 [Widget]。位于该 [LookupBoundary] 之外的 [Widget] 对该方法不可见。树的根节点被视为一个隐式的查找边界。

{@macro flutter.widgets.BuildContext.findAncestorWidgetOfExactType}

### findRootAncestorStateOfType

```dart
T? findRootAncestorStateOfType(BuildContext context)
```

返回 `context` 当前所处的 [LookupBoundary] 范围内、最远的祖先 [StatefulWidget] 组件的 [State] 对象，该对象须为给定类型 `T` 的实例。

该方法的行为与 [BuildContext.findRootAncestorStateOfType] 完全一致，只是它把 `context` 最近的 [LookupBoundary] 祖先视为根节点。位于该 [LookupBoundary] 之外的 [State] 对象对该方法不可见。树的根节点被视为一个隐式的查找边界。

{@macro flutter.widgets.BuildContext.findRootAncestorStateOfType}

### getElementForInheritedWidgetOfExactType

```dart
InheritedElement? getElementForInheritedWidgetOfExactType(
  BuildContext context,
)
```

获取 `context` 当前所处的 [LookupBoundary] 范围内、给定类型 `T` 的最近组件所对应的元素（element）。

`T` 必须是某个具体 [InheritedWidget] 子类的类型。如果找不到这样的元素，则返回 null。

该方法的行为与 [BuildContext.getElementForInheritedWidgetOfExactType] 完全一致，只是它只考虑提供的 [BuildContext] 与其最近的 [LookupBoundary] 祖先之间、指定类型 `T` 的 [InheritedWidget]。位于该 [LookupBoundary] 之外的 [InheritedWidget] 对该方法不可见。树的根节点被视为一个隐式的查找边界。

{@macro flutter.widgets.BuildContext.getElementForInheritedWidgetOfExactType}

### getInheritedWidgetOfExactType

```dart
T? getInheritedWidgetOfExactType(
  BuildContext context, {
  Object? aspect,
})
```

在 `context` 当前所处的 [LookupBoundary] 范围内，获取最近的、给定类型 `T` 的组件，该类型必须是某个具体 [InheritedWidget] 子类的类型。

该方法的行为与 [BuildContext.getInheritedWidgetOfExactType] 完全一致，只是它只考虑提供的 [BuildContext] 与其最近的 [LookupBoundary] 祖先之间、指定类型 `T` 的 [InheritedWidget]。位于该 [LookupBoundary] 之外的 [InheritedWidget] 对该方法不可见。树的根节点被视为一个隐式的查找边界。

{@macro flutter.widgets.BuildContext.getInheritedWidgetOfExactType}

### visitAncestorElements

```dart
void visitAncestorElements(
  BuildContext context,
  ConditionalElementVisitor visitor,
)
```

从构建上下文所对应组件的父节点开始，沿祖先链向上遍历，对每个祖先调用传入的参数，直到到达 [LookupBoundary] 或树的根节点为止。

该方法的行为与 [BuildContext.visitAncestorElements] 完全一致，只是它只遍历到提供的上下文最近的 [LookupBoundary] 祖先为止。树的根节点被视为一个隐式的查找边界。

{@macro flutter.widgets.BuildContext.visitAncestorElements}

### visitChildElements

```dart
void visitChildElements(
  BuildContext context,
  ElementVisitor visitor,
)
```

遍历提供的 `context` 中，非 [LookupBoundary] 的子 [Element]。

该方法的行为与 [BuildContext.visitChildElements] 完全一致，只是它只访问那些不是 [LookupBoundary] 的子节点。

{@macro flutter.widgets.BuildContext.visitChildElements}
