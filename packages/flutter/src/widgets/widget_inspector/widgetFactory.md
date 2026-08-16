---
title: widgetFactory
slug: widgetFactory-variable
---

用于为了组件创建追踪（widget creation tracking）目的而将某个函数标记为组件工厂的注解。

启用组件创建追踪后，框架会为每个组件实例追踪其构造函数调用所在的源代码位置。DevTools 会利用这一信息来提供更好的开发者体验。例如，它使 Flutter Inspector 能够以类似于源代码中定义 UI 的方式来呈现组件树。

[Widget] 的构造函数会被自动插桩（instrument），以追踪构造函数调用所在的源代码位置。然而，在某些情况下，某个函数会充当组件的一种“构造函数”，对这类函数的调用应被视为所返回组件实例的创建位置。

用该注解标注某个函数，即将该函数标记为组件工厂。此后框架就会以对待 [Widget] 构造函数相同的方式对该函数进行插桩。

如果该函数带有可选位置参数（optional positional parameters），追踪功能将无法正常工作。

目前该注解仅支持用于扩展方法（extension method）。

{@tool snippet}

此示例展示了如何使用 [widgetFactory] 注解将某个扩展方法标记为组件工厂：

```dart
extension PaddingModifier on Widget {
  @widgetFactory
  Widget padding(EdgeInsetsGeometry padding) {
    return Padding(padding: padding, child: this);
  }
}
```

在使用上述扩展方法时，框架会将 [Padding] 组件实例的创建位置追踪为调用 `padding` 扩展方法的源代码位置：

```dart
// continuing from previous example...
const Text('Hello World!')
    .padding(const EdgeInsets.all(8));
```

{@end-tool}

另请参阅：

- [组件创建追踪](https://flutter.dev/to/track-widget-creation)的相关文档。
