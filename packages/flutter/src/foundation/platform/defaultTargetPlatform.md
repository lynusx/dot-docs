---
title: defaultTargetPlatform
slug: defaultTargetPlatform-function
---

```dart
TargetPlatform defaultTargetPlatform()
```

与框架当前运行所在平台相匹配的 [TargetPlatform]。

这是 [ThemeData.platform] 的默认值（因此得名）。material 库中的组件应使用 [Theme.of] 来确定当前平台以用于样式设置，而不是直接使用 [defaultTargetPlatform]。处于较低层级、试图模拟底层平台行为的组件和渲染对象，可以直接依赖 [defaultTargetPlatform]。只有在确实需要准确获知当前平台、且不允许有任何覆盖可能时（例如即将调用某个系统 API 时），才应直接使用 [dart:io.Platform] 对象。

在测试环境中，无论宿主平台是什么，返回的平台始终是 [TargetPlatform.android]。（选择 Android 是因为这些测试最初是按照类 Android 行为编写的，后来才为 iOS 增加了平台适配。）测试可以通过平台覆盖类 API（例如 material 库中的 [ThemeData.platform]），或在调试构建中设置 [debugDefaultTargetPlatformOverride]，来检查 iOS 上的行为。

测试还可以通过为测试添加 `variant:` 参数并使用 [TargetPlatformVariant]，来创建针对特定平台的测试。

另请参阅：

- [kIsWeb]，一个布尔值，当应用运行在 web 上时为 `true`；此时 [defaultTargetPlatform] 返回浏览器所运行的平台。
