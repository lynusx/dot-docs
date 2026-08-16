---
title: basicLocaleListResolution
slug: basicLocaleListResolution-function
---

```dart
Locale basicLocaleListResolution(
  List<Locale>? preferredLocales,
  Iterable<Locale> supportedLocales,
)
```

默认的语言区域解析算法。

可以通过 [WidgetsApp.localeListResolutionCallback] 或 [WidgetsApp.localeResolutionCallback] 提供自定义的解析算法。

当没有提供自定义的语言区域解析算法，或两者都解析失败时，Flutter 将默认调用此算法。

该算法以速度优先，代价是在一些边缘情况下解析结果的适配度会略差一些。

该算法会解析为匹配字段最多的最早首选语言区域，匹配优先级依次为：完全匹配、languageCode+countryCode、languageCode+scriptCode、仅 languageCode。

如果某个语言区域仅通过 languageCode 匹配、且不是默认（第一个）语言区域，那么如果存在完全匹配的下一个首选语言区域，它可以取代这个仅 languageCode 的匹配。

当某个 preferredLocale 匹配多个受支持的语言区域时，将解析为 supportedLocales 中列出的第一个匹配项。

当所有首选语言区域都未能匹配时，将返回第一个仅按 countryCode 匹配的项。

当完全没有匹配项时，将返回 [supportedLocales] 中的第一个（默认）语言区域。

综上，主要的匹配优先级为：

1. [Locale.languageCode]、[Locale.scriptCode] 和 [Locale.countryCode]；2. 仅 [Locale.languageCode] 和 [Locale.scriptCode]；3. 仅 [Locale.languageCode] 和 [Locale.countryCode]；4. 仅 [Locale.languageCode]（有一些附加条件，见上文）；5. 仅当所有 [preferredLocales] 都匹配失败时才使用 [Locale.countryCode]；6. 兜底返回 [supportedLocales] 的第一个元素。

该算法不考虑语言距离（各语言之间的相似程度），因此无法处理诸如以下的边缘情况：当不支持 `de`，且 `zh` 在受支持语言区域列表中排在 `fr` 之前时，该算法会将 `de` 解析为 `zh` 而非 `fr`（实际上德语与法语更接近，而非中文）。
