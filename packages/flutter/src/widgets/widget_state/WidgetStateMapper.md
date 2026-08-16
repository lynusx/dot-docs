---
title: WidgetStateMapper
slug: WidgetStateMapper-class
---

使用 [WidgetStateMap] 根据当前 Widget 状态集合解析出单个 `T` 类型值。

{@macro flutter.widgets.WidgetStateMap}

继承 [WidgetStateMapper] 的类可以实现任意其他接口，但只应用于文档中明确支持 [WidgetStateProperty] 对象的字段。

唯一的例外是像 [double] 这样标记为 `base` 或 `final` 的类，因为它们无法被实现——[double] 类型的属性无法同时接受 [WidgetStateProperty] 对象，只能二选一。

例如，[WidgetStateColor.fromMap] 对象可以传给任何接受 [Color] 或 [WidgetStateProperty] 对象的地方，但如果试图访问该 mapper 对象上的 [Color] 字段（如 [Color.value]），则会抛出 [FlutterError]。

## 构造函数

### new

```dart
const WidgetStateMapper(WidgetStateMap<T> map)
```

创建一个 [WidgetStateProperty] 对象，可以使用提供的 [map] 解析出 [T] 类型的值。
