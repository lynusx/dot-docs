---
title: FocusScopeNode
slug: FocusScopeNode-class
---

[FocusNode] 的一个子类，作为其后代的作用域，维护关于哪个后代当前或最近获得过焦点的信息。

_请参阅 [FocusScope] 和 [Focus] 组件，它们分别是管理各自 [FocusScopeNode] 和 [FocusNode] 的实用组件。如果它们不适用，可以直接管理 [FocusScopeNode]。_

[FocusScopeNode] 把 [FocusNode] 组织为若干*作用域*。作用域构成可作为一个整体进行遍历的节点子树。在一个作用域内，系统会记住最近获得过焦点的节点；如果某个节点获得焦点后又被移除，原来的节点会再次获得焦点。

对某个 [FocusScopeNode] 调用 [setFirstFocus]，会把给定的焦点作用域设置为此节点的 [focusedChild]；如果它尚不属于焦点树的一部分，则会被纳入。

{@macro flutter.widgets.FocusNode.lifecycle}
{@macro flutter.widgets.FocusNode.keyEvents}

另请参阅：

- [Focus]：一个管理 [FocusNode] 并为其后代组件提供焦点信息和相关操作访问权限的组件。
- [FocusManager]：一个管理主焦点、并把按键事件分发给已获得焦点节点的单例。

## 构造函数

### new

```dart
FocusScopeNode({
  String? debugLabel,
  FocusOnKeyEventCallback? onKeyEvent,
  FocusOnKeyCallback? onKey,
  bool skipTraversal,
  bool canRequestFocus,
  TraversalEdgeBehavior traversalEdgeBehavior =
      TraversalEdgeBehavior.closedLoop,
  TraversalEdgeBehavior directionalTraversalEdgeBehavior =
      TraversalEdgeBehavior.stop,
})
```

创建一个 [FocusScopeNode]。

所有参数都是可选的。

## 实例属性

### directionalTraversalEdgeBehavior

控制当焦点处于第一项或最后一项时，方向性焦点转移的行为。

改变此字段的值不会立即影响界面。相反，下一次进行焦点遍历时，[FocusTraversalPolicy] 会读取此值并应用新的行为。

### focusedChild

无设置方法
返回此节点的子节点中，如果此作用域节点获得焦点，应该由哪个子节点接收焦点。

如果 [hasFocus] 为 true，则此属性指向此节点当前获得焦点的那个子节点。

如果当前没有获得焦点的子节点，返回 null。

### isFirstFocus

无设置方法
如果此作用域是其父作用域已获焦的子节点，返回 true。

### traversalChildren

重写
无设置方法
遍历允许被 [FocusTraversalPolicy] 遍历到的子节点的一个迭代器。

如果此作用域节点不可获得焦点，或者 [descendantsAreFocusable] 为 false，则返回一个空的可迭代对象。

另请参阅：

- [traversalDescendants]：遍历该节点的所有后代，而不仅仅是直接子节点。

### traversalDescendants

重写
无设置方法
返回所有未设置 [skipTraversal] 标志、且设置了 [canRequestFocus] 标志的后代。

如果此作用域节点不可获得焦点，或者 [descendantsAreFocusable] 为 false，则返回一个空的可迭代对象。

### traversalEdgeBehavior

控制超出某个 [FocusScopeNode] 的第一项和最后一项时的焦点转移行为。

改变此字段的值不会立即影响界面。相反，下一次进行焦点遍历时，[FocusTraversalPolicy] 会读取此值并应用新的行为。

## 实例方法

### autofocus

```dart
void autofocus(FocusNode node)
```

如果此作用域尚无焦点，请求给定的节点成为焦点。

如果给定的节点尚不属于焦点树的一部分，则把它添加为此节点的子节点。

这对于希望在没有其他组件已获得焦点时抢占焦点的组件很有用。

该节点会在一个微任务中收到已获得主焦点的通知，因此通知可能比请求延迟最多一帧。

### requestScopeFocus

```dart
void requestScopeFocus()
```

请求让此作用域本身获得焦点，而不尝试查找应该获得焦点的某个后代。

仅在希望把焦点停留在作用域本身时使用。

### setFirstFocus

```dart
void setFirstFocus(FocusScopeNode scope)
```

使给定的 [scope] 成为此作用域的活动子作用域。

如果给定的 [scope] 尚不属于焦点树的一部分，则将其作为此作用域的子节点添加到树中。如果它已经属于焦点树的一部分，则给定的作用域必须是此作用域的后代。
