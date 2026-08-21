---
title: getMaterialTranslation
slug: getMaterialTranslation-function
---

```dart
GlobalMaterialLocalizations? getMaterialTranslation(
  Locale locale,
  intl.DateFormat fullYearFormat,
  intl.DateFormat compactDateFormat,
  intl.DateFormat shortDateFormat,
  intl.DateFormat mediumDateFormat,
  intl.DateFormat longDateFormat,
  intl.DateFormat yearMonthFormat,
  intl.DateFormat shortMonthDayFormat,
  intl.NumberFormat decimalFormat,
  intl.NumberFormat twoDigitZeroPaddedFormat,
)
```

为给定的 `locale` 创建一个 [GlobalMaterialLocalizations] 实例。

除 `locale` 外，该函数的所有参数都会被传给 [GlobalMaterialLocalizations] 构造函数。（该构造函数的 `localeName` 参数由本函数根据实际的子类构造函数指定。）

本包支持以下语言区域：

{@template material_ui.localizations.languages}

- `af` - 南非荷兰语
- `am` - 阿姆哈拉语
- `ar` - 阿拉伯语
- `as` - 阿萨姆语
- `az` - 阿塞拜疆语
- `be` - 白俄罗斯语
- `bg` - 保加利亚语
- `bn` - 孟加拉语
- `bo` - 藏语
- `bs` - 波斯尼亚语
- `ca` - 加泰罗尼亚语（瓦伦西亚语）
- `cs` - 捷克语
- `cy` - 威尔士语
- `da` - 丹麦语
- `de` - 德语（另有 1 个国家/地区变体）
- `el` - 现代希腊语
- `en` - 英语（另有 8 个国家/地区变体）
- `es` - 西班牙语（卡斯蒂利亚语，另有 20 个国家/地区变体）
- `et` - 爱沙尼亚语
- `eu` - 巴斯克语
- `fa` - 波斯语
- `fi` - 芬兰语
- `fil` - 菲律宾语
- `fr` - 法语（另有 1 个国家/地区变体）
- `ga` - 爱尔兰语
- `gl` - 加利西亚语
- `gsw` - 瑞士德语（阿勒曼尼语、阿尔萨斯语）
- `gu` - 古吉拉特语
- `he` - 希伯来语
- `hi` - 印地语
- `hr` - 克罗地亚语
- `hu` - 匈牙利语
- `hy` - 亚美尼亚语
- `id` - 印度尼西亚语
- `is` - 冰岛语
- `it` - 意大利语
- `ja` - 日语
- `ka` - 格鲁吉亚语
- `kk` - 哈萨克语
- `km` - 高棉语
- `kn` - 卡纳达语
- `ko` - 韩语
- `ky` - 吉尔吉斯语
- `lo` - 老挝语
- `lt` - 立陶宛语
- `lv` - 拉脱维亚语
- `mk` - 马其顿语
- `ml` - 马拉雅拉姆语
- `mn` - 蒙古语
- `mr` - 马拉地语
- `ms` - 马来语
- `my` - 缅甸语
- `nb` - 书面挪威语（Bokmål）
- `ne` - 尼泊尔语
- `nl` - 荷兰语（佛兰芒语）
- `no` - 挪威语
- `or` - 奥里亚语
- `pa` - 旁遮普语
- `pl` - 波兰语
- `ps` - 普什图语
- `pt` - 葡萄牙语（另有 1 个国家/地区变体）
- `ro` - 罗马尼亚语（摩尔多瓦语）
- `ru` - 俄语
- `si` - 僧伽罗语
- `sk` - 斯洛伐克语
- `sl` - 斯洛文尼亚语
- `sq` - 阿尔巴尼亚语
- `sr` - 塞尔维亚语（另有 2 种文字）
- `sv` - 瑞典语
- `sw` - 斯瓦希里语
- `ta` - 泰米尔语
- `te` - 泰卢固语
- `th` - 泰语
- `tl` - 他加禄语
- `tr` - 土耳其语
- `ug` - 维吾尔语
- `uk` - 乌克兰语
- `ur` - 乌尔都语
- `uz` - 乌兹别克语
- `vi` - 越南语
- `zh` - 中文（另有 2 个国家/地区变体和 2 种文字）
- `zu` - 祖鲁语
  {@endtemplate}

一般来说，此方法只用于 [GlobalMaterialLocalizations.delegate]。
