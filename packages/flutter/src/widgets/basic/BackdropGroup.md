---
title: BackdropGroup
slug: BackdropGroup-class
---

一个为所有选择使用它的子级 [BackdropFilter] 组件建立共享背景图层的组件。

共享一个背景滤镜图层可以提升多个背景滤镜的性能。要选择使用共享的 [BackdropGroup]，必须使用专门的 [BackdropFilter.grouped] 构造函数。

## 构造函数

### new

```dart
BackdropGroup({Key? key, required Widget child, BackdropKey? backdropKey})
```

创建一个新的 [BackdropGroup] 组件。

## 静态方法

### of

```dart
BackdropGroup? of(BuildContext context)
```

查找最近的 [BackdropGroup]，如果没有则返回 `null`。

## 实例属性

### backdropKey

该背景组与共享的子级图层一起使用的背景键。
