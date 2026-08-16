---
title: DefaultTransitionDelegate
slug: DefaultTransitionDelegate-class
---

[TransitionDelegate] 的默认实现，当 [Navigator] 未指定 [Navigator.transitionDelegate] 时会使用它。

该过渡委托遵循两条规则。第一，如果进入的路由与退出的路由处于同一位置，进入的路由都会被放置在退出的路由之上。第二，最顶层的路由总是会以带动画的方式过渡；下方的其他所有路由要么以 [Route.currentResult] 完成，要么不带动画地直接添加。

## 构造函数

### new

```dart
const DefaultTransitionDelegate()
```

创建一个默认的过渡委托。
