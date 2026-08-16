---
title: Form
slug: Form-class
---

一个可选的容器，用于将多个表单字段组件（例如 [TextField] 组件）组合在一起。

每个独立的表单字段都应包裹在一个 [FormField] 组件中，并以 [Form] 组件作为它们共同的祖先。调用 [FormState] 上的方法可以保存、重置或校验作为此 [Form] 后代的每个 [FormField]。要获取 [FormState]，可以使用祖先为该 [Form] 的 context 调用 [Form.of]，或者向 [Form] 构造函数传入一个 [GlobalKey] 并调用 [GlobalKey.currentState]。

{@tool dartpad}
此示例展示了一个包含一个用于输入电子邮件地址的 [TextFormField] 和一个用于提交表单的 [ElevatedButton] 的 [Form]。此处使用 [GlobalKey] 来标识该 [Form] 并校验输入内容。

![](https://flutter.github.io/assets-for-api-docs/assets/widgets/form.png)

** See code in examples/api/lib/widgets/form/form.0.dart **
{@end-tool}

另请参阅：

- [GlobalKey]，一个在整个应用中唯一的 key。
- [FormField]，一个维护当前状态的单个表单字段组件。
- [TextFormField]，一个将 [TextField] 组件包裹在 [FormField] 中的便捷组件。

## 构造函数

### new

```dart
const Form({
  Key? key,
  required Widget child,
  bool? canPop,
  PopInvokedCallback? onPopInvoked,
  PopInvokedWithResultCallback<Object?>? onPopInvokedWithResult,
  WillPopCallback? onWillPop,
  VoidCallback? onChanged,
  AutovalidateMode? autovalidateMode,
})
```

为表单字段创建一个容器。

## 静态方法

### maybeOf

```dart
FormState? maybeOf(BuildContext context)
```

返回包含给定 context 的最近 [Form] 组件的 [FormState]；如果找不到，则返回 null。

典型用法如下：

```dart
FormState? form = Form.maybeOf(context);
form?.save();
```

调用此方法会在 [context] 中（如果存在）与最近的 [Form] 建立依赖关系。

另请参阅：

- [Form.of]，与此方法类似，但如果找不到 [Form] 祖先会触发断言。

### of

```dart
FormState of(BuildContext context)
```

返回包含给定 context 的最近 [Form] 组件的 [FormState]。

典型用法如下：

```dart
FormState form = Form.of(context);
form.save();
```

如果找不到 [Form] 祖先，在调试模式下会触发断言，在发布模式下会抛出异常。

调用此方法会在 [context] 中与最近的 [Form] 建立依赖关系。

另请参阅：

- [Form.maybeOf]，与此方法类似，但如果找不到 [Form] 祖先会返回 null。

## 实例属性

### autovalidateMode

用于启用/禁用表单字段的自动校验，并更新它们的错误文本。

{@macro flutter.widgets.FormField.autovalidateMode}

### canPop

{@macro flutter.widgets.PopScope.canPop}

{@tool dartpad}
此示例演示了如何使用此参数，在一次导航 pop 会导致表单数据丢失时显示一个确认对话框。

** See code in examples/api/lib/widgets/form/form.1.dart **
{@end-tool}

另请参阅：

- [onPopInvokedWithResult]，它同样来自 [PopScope]，通常与此参数配合使用。
- [PopScope.canPop]，[Form] 内部会委托给它。

### child

树中位于该组件之下的组件。

这是包含此表单的组件层次结构的根。

{@macro flutter.widgets.ProxyWidget.child}

### onChanged

当某个表单字段发生变化时调用。

除了触发此回调外，所有表单字段自身也会重建。

### onPopInvoked

{@macro flutter.widgets.navigator.onPopInvokedWithResult}

### onPopInvokedWithResult

{@macro flutter.widgets.navigator.onPopInvokedWithResult}

{@tool dartpad}
此示例演示了如何使用此参数，在一次导航 pop 会导致表单数据丢失时显示一个确认对话框。

** See code in examples/api/lib/widgets/form/form.1.dart **
{@end-tool}

另请参阅：

- [canPop]，它同样来自 [PopScope]，通常与此参数配合使用。
- [PopScope.onPopInvokedWithResult]，[Form] 内部会委托给它。

### onWillPop

使表单能够否决用户关闭包含该表单的 [ModalRoute] 的尝试。

如果该回调返回一个解析为 false 的 Future，表单所在的路由将不会被 pop。

另请参阅：

- [WillPopScope]，另一个提供拦截返回按钮方式的组件。
