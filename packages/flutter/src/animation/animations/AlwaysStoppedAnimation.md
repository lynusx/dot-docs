---
title: AlwaysStoppedAnimation
slug: AlwaysStoppedAnimation-class
---

始终停在给定值的动画。

[status] 始终为 [AnimationStatus.forward]。

## 构造函数

### new

```dart
const AlwaysStoppedAnimation(T value)
```

使用给定值创建一个 [AlwaysStoppedAnimation]。

由于 [AlwaysStoppedAnimation] 的 [value] 和 [status] 永远不会改变，因此永远不会调用监听器。所以可以放心地在多处复用同一个 [AlwaysStoppedAnimation] 实例。如果要使用的 [value] 在编译期已知，应将构造函数作为 `const` 构造函数调用。
