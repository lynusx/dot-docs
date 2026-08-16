---
title: ExpansibleController
slug: ExpansibleController-class
---

一个用于管理 [Expansible] 展开状态的控制器。

该类是一个 [ChangeNotifier]，当 [isExpanded] 的值发生变化时会通知其监听者。

该控制器提供了以编程方式展开或折叠组件的方法，并允许外部组件查询当前的展开状态。

控制器的 [expand] 和 [collapse] 方法会导致 [Expansible] 重建，因此不能在 build 方法中调用它们。

不再需要 [ExpansibleController] 时，请记得对其调用 [dispose]。这将确保释放该对象所使用的所有资源。

## 构造函数

### new

```dart
ExpansibleController()
```

创建一个与 [Expansible.controller] 配合使用的控制器。

## 静态方法

### maybeOf

```dart
ExpansibleController? maybeOf(BuildContext context)
```

从包围给定 context 的、此类最近的实例中查找 [Expansible]，并返回其 [ExpansibleController]。

如果没有 [Expansible] 包围给定的 context，则返回 null。若希望在这种情况下抛出异常，请改用 [of] 而不是此函数。

另请参阅：

- [of]，与此函数类似，但在没有 [Expansible] 包围给定 context 时会抛出异常。

### of

```dart
ExpansibleController of(BuildContext context)
```

查找包围给定 context 的、最近的 [Expansible] 实例所对应的 [ExpansibleController]。

如果没有 [Expansible] 包围给定的 context，调用此方法会在调试模式下触发断言，在发布模式下抛出异常。

如果希望在没有 [Expansible] 时返回 null，请改用 [maybeOf]。

[ExpansibleController.of] 函数的典型用法是在 [Expansible] 的后代组件的 `build` 方法中调用它。

## 实例属性

### isExpanded

无 setter
使用此控制器构建的可展开组件是否处于展开状态。

该属性不考虑动画因素。即使展开动画尚未完成，它也会报告为 `true`。

若要在此属性发生变化时收到通知，请使用 [ExpansibleController.addListener] 为控制器添加一个监听者。

另请参阅：

- [expand]，用于展开该可展开组件。
- [collapse]，用于折叠该可展开组件。

## 实例方法

### collapse

```dart
void collapse()
```

折叠使用此控制器构建的 [Expansible]。

如果该组件已处于折叠状态（参见 [isExpanded]），调用此方法不会产生任何效果。

调用此方法可能会导致 [Expansible] 重建，因此不能在 build 方法中调用它。

调用此方法会通知此控制器已注册的监听者，展开状态已发生变化。

另请参阅：

- [expand]，用于展开 [Expansible]。
- [isExpanded]，用于检查 [Expansible] 是否已展开。

### expand

```dart
void expand()
```

展开使用此控制器构建的 [Expansible]。

如果该组件已处于展开状态（参见 [isExpanded]），调用此方法不会产生任何效果。

调用此方法可能会导致 [Expansible] 重建，因此不能在 build 方法中调用它。

调用此方法会通知此控制器已注册的监听者，展开状态已发生变化。

另请参阅：

- [collapse]，用于折叠该可展开组件。
- [isExpanded]，用于检查该可展开组件是否已展开。

### toggle

```dart
void toggle()
```

用于切换当前 [isExpanded] 状态的便捷方法。

调用此方法可能会导致 [Expansible] 重建，因此不能在 build 方法中调用它。

调用此方法会通知此控制器已注册的监听者，展开状态已发生变化。

另请参阅：

- [expand]，用于展开 [Expansible]。
- [collapse]，用于折叠 [Expansible]。
- [isExpanded]，用于检查 [Expansible] 是否已展开。
