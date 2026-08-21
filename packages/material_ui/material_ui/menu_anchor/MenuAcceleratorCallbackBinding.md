---
title: MenuAcceleratorCallbackBinding
slug: MenuAcceleratorCallbackBinding-class
---

一个 [InheritedWidget]，为后代的 [MenuAcceleratorLabel] 提供按下加速键时要调用的函数。

创建供 [MenuAnchor] 或 [MenuBar] 使用的自定义菜单项时会用到它。内置的菜单项（如 [MenuItemButton] 和 [SubmenuButton]）内部已经提供了这一层包装。

## 构造函数

### new

```dart
const MenuAcceleratorCallbackBinding({
  super.key,
  VoidCallback? onInvoke,
  bool hasSubmenu = false,
  required super.child,
})
```

创建一个 const 的 [MenuAcceleratorCallbackBinding]。

[child] 参数是必需的。

## 静态方法

### maybeOf

```dart
MenuAcceleratorCallbackBinding? maybeOf(BuildContext context)
```

返回给定上下文中活跃的 [MenuAcceleratorCallbackBinding]（如果存在），并建立一种依赖关系，使 [onInvoke] 发生变化时该上下文会重建。

如果没有找到 [MenuAcceleratorCallbackBinding]，则返回 null。

另请参阅：

- [of]，与此方法类似，但在找不到 [MenuAcceleratorCallbackBinding] 时会触发断言。

### of

```dart
MenuAcceleratorCallbackBinding of(BuildContext context)
```

返回给定上下文中活跃的 [MenuAcceleratorCallbackBinding]，并建立一种依赖关系，使 [onInvoke] 发生变化时该上下文会重建。

如果没有找到 [MenuAcceleratorCallbackBinding]，在调试模式下会触发断言，在发布模式下会抛出异常。

另请参阅：

- [maybeOf]，与此方法类似，但在找不到 [MenuAcceleratorCallbackBinding] 时返回 null。

## 实例属性

### hasSubmenu

关联的标签是否会承载自己的子菜单。

此设置决定加速键何时处于活跃状态，因为打开子菜单的菜单项在子菜单展开时其加速键不应处于活跃状态。

### onInvoke

按下后代 [MenuAcceleratorLabel] 中定义的加速键时要调用的函数。

如果设置为 null，则不会启用该加速键。
