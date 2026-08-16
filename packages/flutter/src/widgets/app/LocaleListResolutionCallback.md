---
title: LocaleListResolutionCallback
slug: LocaleListResolutionCallback-typedef
---

```dart
typedef LocaleListResolutionCallback =
    Locale? Function(List<Locale>? locales, Iterable<Locale> supportedLocales)
```

[WidgetsApp.localeListResolutionCallback] 的函数签名。

[LocaleListResolutionCallback] 负责在应用启动时，以及用户更改设备的语言区域列表时，计算应用 [Localizations] 对象的语言区域。

[locales] 列表是应用启动时设备的首选语言区域列表，或应用启动后用户选择的设备首选语言区域列表。该列表按优先级排序。如果该列表为 null 或为空，则说明 Flutter 尚未从平台接收到语言区域信息。[supportedLocales] 参数就是 [WidgetsApp.supportedLocales] 的值。

另请参阅：

- [LocaleResolutionCallback]，只接受一个默认语言区域（而非列表），且只有在本回调失败或为 null 时才会被尝试。相比 [LocaleResolutionCallback]，更推荐使用 [LocaleListResolutionCallback]。
