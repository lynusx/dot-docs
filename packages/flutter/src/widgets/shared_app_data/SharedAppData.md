---
title: SharedAppData
slug: SharedAppData-class
---

支持将键/值数据与其 `child` 及其所有后代共享。

- `SharedAppData.getValue(context, key, initCallback)` 会对该 key 建立依赖关系，并从共享数据表中返回该 key 对应的值。如果该 key 尚不存在对应的值，则使用 initCallback 来创建初始值。

- `SharedAppData.setValue(context, key, value)` 会更改共享数据表中某一项的值，并强制依赖该项的组件进行重建。

如果某个组件的 build 方法使用了 SharedAppData.getValue(context, keyword, initCallback)，就会对 SharedAppData 建立依赖关系。当通过 SharedAppData.setValue() 更改 keyword 对应的值时，该组件就会被重建。SharedAppData 所管理的值应当是不可变的：值本身发生的内部变化不会导致依赖该值的组件被重建。

该组件的一个实例会由 [WidgetsApp] 自动创建。

与组件子树共享数据的方式有很多种。这个类基于 [InheritedModel]（它是一种 [InheritedWidget]）。它旨在供那些需要在自身组件之间共享少量数据的软件包使用。

SharedAppData 并不打算取代 Provider 或其他任何通用的应用状态管理系统。SharedAppData 适用于这样的场景：某个软件包的自定义组件需要共享一个或少数几个可以延迟初始化的不可变数据对象。它的存在是为了让这类软件包能够提供自定义组件，而不必要求开发者在自己的应用中额外添加一个特定于该软件包的顶层组件。

创建 SharedAppData key 时，为避免与其他软件包发生潜在冲突，一种好方法是使用静态的 `Object()` 值。下面的 `SharedObject` 示例就采用了这种做法。

{@tool dartpad}
以下示例演示了如何使用自动创建的 [SharedAppData]。按下按钮会导致 'foo' 和 'bar' 这两个 key 对应的值发生变化，而这些变化只会导致依赖这些 key 的组件被重建。

** See code in examples/api/lib/widgets/shared_app_data/shared_app_data.0.dart **
{@end-tool}

{@tool dartpad}
以下示例演示了如何在应用内共享一个延迟计算的单一值。提供自定义组件的 Flutter 软件包可以采用这种方式，与这些组件的实例共享一个（可能是私有的）值。

** See code in examples/api/lib/widgets/shared_app_data/shared_app_data.1.dart **
{@end-tool}

## 构造函数

### new

```dart
const SharedAppData({Key? key, required Widget child})
```

创建一个基于 [InheritedModel] 的组件，支持以关键字限定的构建依赖关系。后代组件通过 [SharedAppData.getValue] 建立这类依赖关系，并通过 [SharedAppData.setValue] 触发重建。

该组件由 [WidgetsApp] 自动创建。

## 静态方法

### getValue

```dart
V getValue(
  BuildContext context,
  K key,
  SharedAppDataInitCallback<V> init,
)
```

返回应用模型中 `key` 对应的值，并确保每当 `key` 的值通过 [SharedAppData.setValue] 发生变化时，指定的上下文都会被重建。

如果 `key` 尚不存在对应的值，则使用 `init` 回调生成一个初始值。该回调应返回一个不可变的值，因为值本身发生的内部变化不会导致依赖它的组件被重建。

依赖应用模型中 `key` 对应值的组件，应在其 `build` 方法中使用此方法，以确保该值发生变化时组件会被重建。

类型参数 `K` 为关键字的类型，`V` 为值的类型。

### setValue

```dart
void setValue(BuildContext context, K key, V value)
```

更改应用模型中 `key` 对应的 `value`，并重建所有通过 [SharedAppData.getValue] 对 `key` 建立了依赖关系的组件。

如果 `value` 与 `key` 当前的值 `==` 相等，则不会重建任何内容。

`value` 应当是不可变的，因为值本身发生的内部变化不会导致依赖它的组件被重建。

与 [SharedAppData.getValue] 不同，此方法**不会**在 `context` 与 `key` 之间建立依赖关系。

类型参数 `K` 为值的关键字类型，`V` 为值的类型。

## 实例属性

### child

该组件在组件树中的下一级子组件。

{@macro flutter.widgets.ProxyWidget.child}
