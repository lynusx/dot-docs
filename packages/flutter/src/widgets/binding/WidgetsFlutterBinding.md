---
title: WidgetsFlutterBinding
slug: WidgetsFlutterBinding-class
---

面向基于 Widgets 框架的应用的具体 binding 实现。

这是将框架与 Flutter 引擎粘合在一起的桥梁。

使用 Widgets 框架时，必须使用这个 binding，或者使用另一个实现了相同接口的 binding。以下这些 mixin 共同实现了这个 binding：

- [GestureBinding]，实现命中测试的基础功能。
- [SchedulerBinding]，引入帧（frame）的概念。
- [ServicesBinding]，提供对插件子系统的访问。
- [PaintingBinding]，支持图片解码。
- [SemanticsBinding]，支持无障碍功能。
- [RendererBinding]，处理渲染树。
- [WidgetsBinding]，处理组件树。

## 静态方法

### ensureInitialized

```dart
WidgetsBinding ensureInitialized()
```

返回一个实现了 [WidgetsBinding] 的 binding 实例。如果尚未初始化任何 binding，则会使用 [WidgetsFlutterBinding] 类来创建并初始化一个。

只有在需要 binding 在调用 [runApp] 之前就完成初始化时，才需要调用该方法。

在 `flutter_test` 框架中，[testWidgets] 会把 binding 实例初始化为 [TestWidgetsFlutterBinding]，而不是 [WidgetsFlutterBinding]。参见 [TestWidgetsFlutterBinding.ensureInitialized]。
