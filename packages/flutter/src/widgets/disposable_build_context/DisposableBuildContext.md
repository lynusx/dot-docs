---
title: DisposableBuildContext
slug: DisposableBuildContext-class
---

提供对 [BuildContext] 的非泄漏（non-leaking）访问。

只有当 [BuildContext] 指向一个活跃的 [Element] 时，它才是有效的。一旦该 [Element] 被卸载，就不应再访问该 [BuildContext]。这个类使得 [StatefulWidget] 能够安全地与其他对象共享其构建上下文（build context）。

该对象的创建者必须保证以下几点：

1. 在 [State.initState] 期间或之后、[State.dispose] 之前创建该对象。特别要注意，不要试图从 state 的构造函数中创建它。2. 在 [State.dispose] 中调用 [dispose]。

该对象在被释放（dispose）之后，不会继续持有该 [State]。

## 构造函数

### new

```dart
DisposableBuildContext(T? _state)
```

创建一个提供 [BuildContext] 访问能力、且不会造成 [State] 泄漏的对象。

创建者必须在 [State] 被释放时调用 [dispose]。

此时 [State.mounted] 必须为 true。

## 实例属性

### context

无 setter
提供对构建上下文的安全访问。

如果 [dispose] 已被调用，则返回 null。

否则，会断言 [_state] 仍处于挂载状态，并返回其上下文。

## 实例方法

### dispose

```dart
void dispose()
```

将该 [BuildContext] 标记为已释放。

该对象的创建者必须在其 [Element] 被卸载时（即 [State.dispose] 被调用时）调用 [dispose]。
