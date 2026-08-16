---
title: ChildBackButtonDispatcher
slug: ChildBackButtonDispatcher-class
---

[BackButtonDispatcher] 的一个变体，它会监听来自父级返回按钮分发器的通知，并可以从父级夺取处理这类通知的优先权。

在多个 [Router] 相互嵌套时会很有用。

可以使用 [Router.of] 获取最近的祖先 [Router] 的引用，从中找到 [Router.backButtonDispatcher]，然后将其作为 [ChildBackButtonDispatcher] 的 [parent]。

## 构造函数

### new

```dart
ChildBackButtonDispatcher(BackButtonDispatcher parent)
```

创建一个作为另一个返回按钮分发器子级的分发器。

## 实例属性

### parent

调用 [takePriority] 时，此对象将尝试从中夺取优先权的返回按钮分发器。

该父级必须先注册监听器，此子对象的 [takePriority] 或 [deferTo] 方法才能被使用。

## 实例方法

### notifiedByParent

```dart
Future<bool> notifiedByParent(Future<bool> defaultValue)
```

此子级返回按钮分发器的父级决定让此子级处理 [BackButtonDispatcher.invokeCallback] 中的回调调用请求。

如果此子级将处理该请求，返回值为 true 的布尔 future；否则返回值为 false 的布尔 future。
