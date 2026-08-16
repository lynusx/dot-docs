---
title: LocaleResolutionCallback
slug: LocaleResolutionCallback-typedef
---

```dart
typedef LocaleResolutionCallback =
    Locale? Function(Locale? locale, Iterable<Locale> supportedLocales)
```

{@template flutter.widgets.LocaleResolutionCallback}
[WidgetsApp.localeResolutionCallback] 的函数签名。

建议尽可能提供 [LocaleListResolutionCallback] 而非 [LocaleResolutionCallback]，因为 [LocaleResolutionCallback] 只能接收到 [LocaleListResolutionCallback] 所提供信息的一个子集。

[LocaleResolutionCallback] 负责在应用启动时，以及在 [LocaleListResolutionCallback] 失败或未提供之后用户更改设备默认语言区域时，计算应用 [Localizations] 对象的语言区域。

如果应用是通过 [WidgetsApp.new] 的 `locale` 参数以指定语言区域创建的，也会使用该回调。

[locale] 的值可以是 [WidgetsApp.locale] 的值、应用启动时设备的默认语言区域，或应用启动后用户选择的设备语言区域。默认语言区域是首选语言区域列表中的第一个。如果 [locale] 为 null，则说明 Flutter 尚未从平台接收到语言区域信息。[supportedLocales] 参数就是 [WidgetsApp.supportedLocales] 的值。

另请参阅：

- [LocaleListResolutionCallback]，接受一个首选语言区域列表（而非单个语言区域）。[LocaleListResolutionCallback] 的解析结果优先于 [LocaleResolutionCallback]。
  {@endtemplate}
