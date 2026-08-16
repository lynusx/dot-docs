---
title: DismissMenuAction
slug: DismissMenuAction-class
---

一个用于关闭与给定 [MenuController] 关联的所有菜单的 action。

另请参阅：

- [MenuAnchor]：一个采用 Material 主题、承载级联子菜单的组件。
- [MenuBar]：一个定义带级联子菜单的菜单栏的组件。
- [RawMenuAnchor]：一个承载级联子菜单的组件。
- [MenuController]：用于管理由 [RawMenuAnchor] 创建的菜单的控制器。

## 构造函数

### new

```dart
DismissMenuAction({required MenuController controller})
```

创建一个 [DismissMenuAction]。

## 实例属性

### controller

用于管理该 action 被调用时应关闭的菜单的 [MenuController]。
