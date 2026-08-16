---
title: PageTransitionsBuilder
slug: PageTransitionsBuilder-class
---

为 [PageRoute] 定义页面过渡动画。

PageTransitionsBuilder 可以直接与任何设计体系中的组件层原语（widget layer primitives）搭配使用。自定义的 [PageRoute] 子类可以接受一个 PageTransitionsBuilder，并在重写 [ModalRoute.buildTransitions] 时委托给其 [buildTransitions] 方法。这样就能实现可复用的过渡动画，并与 [Navigator] 以及其他导航原语配合使用。

## 使用示例

{@tool dartpad}
本示例展示了如何创建一个自定义的 [PageTransitionsBuilder]，使新页面从右侧滑入的同时淡入，以及如何将其与自定义的 [PageRoute] 配合使用。

** See code in examples/api/lib/widgets/page_transitions_builder/page_transitions_builder.0.dart **
{@end-tool}

举例来说，在 Material 库中，[PageTransitionsTheme] 会使用此类来定义 [MaterialPageRoute] 的页面过渡动画。应用可以为 [ThemeData.pageTransitionsTheme] 配置构建器映射表，以便针对不同平台自定义 [MaterialPageRoute] 的默认页面过渡动画。

另请参阅：

- [PageTransitionsTheme]，使用此类来配置页面过渡效果。
- [MaterialPageRoute]，使用此类来构建其过渡效果。
- [FadeUpwardsPageTransitionsBuilder]，定义了一种与 Android O 提供的页面过渡效果类似的过渡效果。
- [OpenUpwardsPageTransitionsBuilder]，定义了一种与 Android P 提供的页面过渡效果类似的过渡效果。
- [ZoomPageTransitionsBuilder]，定义了默认的页面过渡效果，与 Android Q 中提供的效果类似。
- [CupertinoPageTransitionsBuilder]，定义了一种与原生 iOS 页面过渡效果相匹配的水平过渡效果。
- [FadeForwardsPageTransitionsBuilder]，定义了一种与 Android U 提供的页面过渡效果类似的过渡效果。

## 构造函数

### new

```dart
const PageTransitionsBuilder()
```

抽象 const 构造函数。此构造函数使子类可以提供 const 构造函数，从而能够在 const 表达式中使用。

## 实例属性

### delegatedTransition

无 setter
为上一个路由提供次要过渡效果。

{@macro flutter.widgets.delegatedTransition}

### reverseTransitionDuration

无 setter
{@macro flutter.widgets.TransitionRoute.reverseTransitionDuration}

默认值为 300 毫秒。

### transitionDuration

无 setter
{@macro flutter.widgets.TransitionRoute.transitionDuration}

默认值为 300 毫秒。

## 实例方法

### buildTransitions

```dart
Widget buildTransitions(
  PageRoute<T> route,
  BuildContext context,
  Animation<double> animation,
  Animation<double> secondaryAnimation,
  Widget child,
)
```

使用一个或多个过渡组件包裹该子组件，用于定义 [route] 进入和离开屏幕的方式。

子类需要重写此方法来创建过渡动画。

[MaterialPageRoute.buildTransitions] 方法就是一个使用此方法来构建过渡效果的例子。它通过 `Theme.of(context).pageTransitionsTheme` 查找当前的 [PageTransitionsTheme]，并根据该主题的 [ThemeData.platform]，使用相应的 [PageTransitionsBuilder] 委托给此方法。
