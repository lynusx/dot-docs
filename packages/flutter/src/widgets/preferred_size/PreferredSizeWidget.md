---
title: PreferredSizeWidget
slug: PreferredSizeWidget-class
---

用于表示组件在不受其他约束时倾向的尺寸的接口。

在少数情况下（尤其是 [AppBar] 和 [TabBar]），并不希望组件自行约束自身的尺寸，但组件又需要对外暴露一个首选或"默认"尺寸。例如，主 [Scaffold] 会将其 app bar 的高度设置为该 app bar 的首选高度加上系统状态栏的高度。

需要了解子组件首选尺寸的组件，可以通过将其 `child` 属性的类型设为此类而不是 [Widget]，来要求子组件实现此接口。

可以使用 [PreferredSize] 为任意组件赋予一个首选尺寸。

## 实例属性

### preferredSize

无 setter
此组件在不受其他约束时倾向的尺寸。

在许多情况下，只需要定义一个首选维度即可。例如 [Scaffold] 只依赖于其 app bar 的首选高度。在这种情况下，该方法的实现只需返回 `Size.fromHeight(myAppBarHeight)` 即可。
