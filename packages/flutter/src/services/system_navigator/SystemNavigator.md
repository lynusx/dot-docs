---
title: SystemNavigator
slug: SystemNavigator-class
---

控制系统导航栈的特定方面。

## 静态方法

### pop

```dart
Future<void> pop({bool? animated})
```

移除最顶层的 Flutter 实例，显示其之前所在的内容。

在 Android 上，会将此 activity 从栈中移除，并返回上一个 activity。

在 iOS 上，如果根视图控制器是 `UINavigationController`，则调用 `popViewControllerAnimated:`；如果最顶层的视图控制器是 `FlutterViewController`，则调用 `dismissViewControllerAnimated:completion:`。

可选参数 `animated` 在除 iOS 外的所有平台上都会被忽略，在 iOS 上它是上述方法的一个参数。

应优先使用此方法，而不是调用 `dart:io` 的 [exit] 方法，因为后者可能导致底层平台表现得如同应用崩溃了一样。

### routeInformationUpdated

```dart
Future<void> routeInformationUpdated({
  @Deprecated(
    'Pass Uri.parse(location) to uri parameter instead. '
    'This feature was deprecated after v3.8.0-3.0.pre.',
  )
  String? location,
  Uri? uri,
  Object? state,
  bool replace = false,
})
```

通知平台路由信息发生了变化。

在 Web 平台上，此方法的行为会根据单条目历史模式或多条目历史模式而有所不同。使用 [selectSingleEntryHistory] 和 [selectMultiEntryHistory] 在两种模式之间切换。

对于单条目模式，此方法会替换当前历史条目中的 URL 和状态，`replace` 标志会被忽略。

对于多条目模式，如果 `replace` 为 false，此方法会在当前条目之上创建一条新的历史条目，因此用户会处于一个新的历史条目上，就像访问了一个新页面一样，浏览器的后退按钮会把用户带回上一个条目。如果 `replace` 为 true，此方法只会更新当前历史条目中的 URL 和状态，而不会推入新的条目。

此方法在其他平台上会被忽略。

`replace` 标志默认为 false。

### selectMultiEntryHistory

```dart
Future<void> selectMultiEntryHistory()
```

选择多条目历史模式。

在 Web 平台上，这会将浏览器的历史模型切换为跟踪 [routeInformationUpdated] 全部更新、以形成一个历史栈的模式。这是默认模式。

目前此方法在其他平台上会被忽略。

另请参阅：

- [selectSingleEntryHistory]，强制历史记录只保留一个条目。

### selectSingleEntryHistory

```dart
Future<void> selectSingleEntryHistory()
```

选择单条目历史模式。

在 Web 平台上，这会将浏览器的历史模型切换为只跟踪单个条目的模式，因此调用 [routeInformationUpdated] 会替换当前条目。

目前此方法在其他平台上会被忽略。

另请参阅：

- [selectMultiEntryHistory]，使浏览器历史记录可以拥有多个条目。

### setFrameworkHandlesBack

```dart
Future<void> setFrameworkHandlesBack(bool frameworkHandlesBack)
```

通知平台 Flutter 框架是否会处理返回事件。

目前，此方法仅用于 Android，用于告知系统在应用退出时是否使用预测性返回手势。当此值为 true 时，预测性返回会被禁用。

另请参阅：

- 原生 Android 应用中预测性返回手势的[迁移指南](https://developer.android.com/guide/navigation/predictive-back-gesture)。

