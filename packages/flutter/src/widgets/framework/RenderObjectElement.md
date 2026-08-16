---
title: RenderObjectElement
slug: RenderObjectElement-class
---

以 [RenderObjectWidget] 作为其配置的 [Element]。

[RenderObjectElement] 对象在渲染树中关联着一个 [RenderObject]，负责处理布局、绘制和命中测试等具体操作。

可以与 [ComponentElement] 对比。

关于元素生命周期的详细信息，参见 [Element] 处的讨论。

## 编写 RenderObjectElement 子类

大多数 [RenderObject] 使用以下三种常见的子对象模型之一：

- 没有子对象的叶渲染对象：由 [LeafRenderObjectElement] 类处理这种情况。

- 单个子对象：由 [SingleChildRenderObjectElement] 类处理这种情况。

- 子对象的链表：由 [MultiChildRenderObjectElement] 类处理这种情况。

然而，有时渲染对象的子对象模型更复杂。也许它有一个二维的子对象数组，也许它按需构造子对象，也许它包含多个列表。在这类情况下，配置该 [RenderObject] 的 [Widget] 所对应的 [Element] 就需要是 [RenderObjectElement] 的一个新子类。

这样的子类负责管理子对象——具体来说，是此对象的 [Element] 子对象，以及其对应 [RenderObject] 的 [RenderObject] 子对象。

### 特化 getter

[RenderObjectElement] 对象的大部分工作时间都花在充当其 [widget] 和其 [renderObject] 之间的中介上。通常不建议特化 [widget] 这个 getter，而是建议在各个调用点处进行类型转换，以避免在这个具体实现之外增加额外开销。

```dart
class FooElement extends RenderObjectElement {
  FooElement(super.widget);

  // Specializing the renderObject getter is fine because
  // it is not performance sensitive.
  @override
  RenderFoo get renderObject => super.renderObject as RenderFoo;

  void _foo() {
    // For the widget getter, though, we prefer to cast locally
    // since that results in better overall performance where the
    // casting isn't needed:
    final Foo foo = widget as Foo;
    // ...
  }

  // ...
}
```

### 槽位（Slots）

每个子 [Element] 都对应一个应当作为子对象附加到此元素渲染对象上的 [RenderObject]。

然而，元素的直接子元素未必就是最终产生它们所对应实际 [RenderObject] 的那个元素。例如，一个 [StatelessElement]（[StatelessWidget] 的元素）对应的，是它的子元素（由其 [StatelessWidget.build] 方法返回的元素）所对应的那个 [RenderObject]。

因此，每个子对象都会被分配一个 _[slot]_ 令牌。这是一个含义仅对此 [RenderObjectElement] 节点私有的标识符。当最终产生 [RenderObject] 的子孙准备好将其附加到此节点的渲染对象上时，会把这个槽位令牌传回此节点，这样此节点就能低成本地确定该子渲染对象相对于父渲染对象中其他子对象应该放在哪个位置。

一个子对象的 [slot] 是在父级调用 [updateChild] 来膨胀该子对象时确定的（见下一节）。可以通过调用 [updateSlotForChild] 来更新它。

### 更新子对象

在元素生命周期的早期，框架会调用 [mount] 方法。这个方法应该为每个子对象调用 [updateChild]，传入该子对象的组件以及该子对象的槽位，从而获得一份子 [Element] 列表。

之后，框架会调用 [update] 方法。在这个方法中，[RenderObjectElement] 应该为每个子对象调用 [updateChild]，传入在 [mount] 期间或上一次运行 [update] 时（以较近的一次为准）获得的 [Element]、新的 [Widget] 以及槽位。这样就能为该对象提供一份新的 [Element] 对象列表。

在可能的情况下，[update] 方法应该尝试将上一轮的元素映射到新一轮的组件上。例如，如果上一轮的某个元素配置了特定的 [Key]，而新一轮的某个组件拥有相同的键，那么它们应该被配对，旧元素应该用该组件（以及对应新组件新位置的槽位）来更新。[updateChildren] 方法在这方面可能会有帮助。

应该按照子对象的逻辑顺序调用 [updateChild]。这个顺序可能会有影响；例如，如果两个子对象在其 build 方法中都使用了 [PageStorage] 的 `writeState` 功能（且都没有 [Widget.key]），那么第一个写入的状态会被第二个覆盖。

#### 在构建阶段动态确定子对象

子组件不一定非要原样来自此元素的组件。它们也可以通过回调动态生成，或以其他更具创造性的方式生成。

#### 在布局阶段动态确定子对象

如果组件需要在布局时生成，那么在 [mount] 和 [update] 方法中生成它们是行不通的：此时此元素渲染对象的布局尚未开始。取而代之的做法是，[update] 方法可以将该渲染对象标记为需要布局（参见 [RenderObject.markNeedsLayout]），然后该渲染对象的 [RenderObject.performLayout] 方法可以回调该元素，让它生成组件并相应地调用 [updateChild]。

要让渲染对象在布局期间调用元素，必须使用 [RenderObject.invokeLayoutCallback]。要让元素在其 [update] 方法之外调用 [updateChild]，必须使用 [BuildOwner.buildScope]。

框架在正常操作中提供的检查，比在布局期间执行构建时要多得多。正因如此，创建具有布局期构建语义的组件时应格外小心。

#### 处理构建时的错误

如果一个元素调用某个构建器函数来获取其子对象的组件，可能会发现该构建过程抛出了异常。这类异常应该用 [FlutterError.reportError] 捕获并报告。如果需要一个子对象，但构建器以这种方式失败了，可以改用一个 [ErrorWidget] 实例。

### 分离子对象

在使用 [GlobalKey] 时，一个子对象有可能在此元素被更新之前，就被另一个元素主动移除。（具体来说，这发生在以某个特定 [GlobalKey] 为根的子树，正从此元素被移动到构建阶段中更早处理的另一个元素时。）发生这种情况时，会用受影响的子元素的引用来调用此元素的 [forgetChild] 方法。

[RenderObjectElement] 子类的 [forgetChild] 方法必须将该子元素从其子对象列表中移除，这样下次它 [update] 其子对象时，就不会再考虑这个已移除的子对象。

出于性能考虑，如果元素数量很多，通过将被遗忘的元素存储在一个 [Set] 中来跟踪它们，可能会比主动修改本地记录的子对象列表和所有槽位的标识更快。例如可参考 [MultiChildRenderObjectElement] 的实现。

### 维护渲染对象树

一旦某个子孙产生了一个渲染对象，它就会调用 [insertRenderObjectChild]。如果该子孙的槽位标识发生变化，它就会调用 [moveRenderObjectChild]。如果某个子孙消失了，它就会调用 [removeRenderObjectChild]。

这三个方法应该相应地更新渲染树，分别将给定的子渲染对象附加到、移动到、或从此元素自身的渲染对象上分离。

### 遍历子对象

如果一个 [RenderObjectElement] 对象拥有任何子 [Element]，就必须在其 [visitChildren] 方法的实现中将它们暴露出来。这个方法被框架内部的许多机制使用，因此应该保持高效。测试框架和 [debugDumpApp] 也会使用它。

## 构造函数

### new

```dart
RenderObjectElement(Widget widget)
```

创建一个以给定组件作为其配置的元素。

## 实例属性

### renderObject

重写
无设置方法
此元素底层的 [RenderObject]。

如果此元素已经被 [unmount]，那么这个 getter 会抛出异常。

## 实例方法

### insertRenderObjectChild

```dart
void insertRenderObjectChild(
  covariant RenderObject child,
  covariant Object? slot,
)
```

将给定的子对象插入到 [renderObject] 中给定的槽位处。

{@template flutter.widgets.RenderObjectElement.insertRenderObjectChild}
`slot` 的语义由此元素决定。例如，如果此元素只有一个子对象，槽位应该始终为 null。如果此元素拥有一个子对象列表，那么用 [IndexedSlot] 包装的前一个兄弟元素会是槽位的一个便捷取值。
{@endtemplate}

### moveRenderObjectChild

```dart
void moveRenderObjectChild(
  covariant RenderObject child,
  covariant Object? oldSlot,
  covariant Object? newSlot,
)
```

将给定的子对象从给定的旧槽位移动到给定的新槽位。

可以保证给定的子对象以 [renderObject] 作为其父级。

{@macro flutter.widgets.RenderObjectElement.insertRenderObjectChild}

只有当 [updateChild] 最终以一个已存在的 [Element] 子对象和一个与该元素之前所拥有槽位不同的 `slot` 被调用时，才会调用这个方法。例如，[MultiChildRenderObjectElement] 就会这样做，而 [SingleChildRenderObjectElement] 不会（因为其 `slot` 始终为 null）。如果一个 [Element] 拥有一组特定的槽位，且每个子对象始终使用相同的槽位（并且不同槽位中的子对象永远不会因为要用另一个槽位的元素来更新某个槽位而互相比较），那么它就永远不会调用这个方法。

### removeRenderObjectChild

```dart
void removeRenderObjectChild(
  covariant RenderObject child,
  covariant Object? slot,
)
```

将给定的子对象从 [renderObject] 中移除。

可以保证给定的子对象此前是以给定的 `slot` 被插入的，并且以 [renderObject] 作为其父级。
