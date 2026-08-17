---
title: Locale
slug: Locale-class
---

用于选择用户语言及格式偏好的标识符。

它代表一个 [Unicode 语言标识符](https://www.unicode.org/reports/tr35/#Unicode_language_identifier)（即不带 Locale 扩展），但不支持变体（variant）。

Locale 会根据 [IANA 语言子标签注册表](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry) 中的"首选值"条目进行规范化。例如，`const Locale('he')` 和 `const Locale('iw')` 相等，且都具有 [languageCode] `he`，因为 `iw` 是一个已弃用的语言子标签，已被子标签 `he` 取代。

另请参阅：

- [PlatformDispatcher.locale]，指定系统当前选择的 [Locale]。

## 构造函数

### new

```dart
const Locale(String _languageCode, [String? _countryCode])
```

创建一个新的 Locale 对象。第一个参数是主要的语言子标签，第二个参数是地区（也称"国家"）子标签。

例如：

```dart
const Locale swissFrench = Locale('fr', 'CH');
const Locale canadianFrench = Locale('fr', 'CA');
```

主要语言子标签不能为空。地区子标签是可选的：如果没有地区/国家子标签，应省略该参数，或传入 `null` 而非空字符串。

子标签的值*区分大小写*，必须是根据 CLDR 补充数据认定的合法子标签：[language](https://github.com/unicode-org/cldr/blob/master/common/validity/language.xml)、[region](https://github.com/unicode-org/cldr/blob/master/common/validity/region.xml)。主要语言子标签必须是 2 到 8 个小写字母，但不能是 4 个字母；地区子标签必须是两个大写字母或三位数字。参阅 [Unicode 语言标识符](https://www.unicode.org/reports/tr35/#Unicode_language_identifier)规范。

默认情况下不会检查合法性，但某些方法可能会丢弃非法数据。

另请参阅：

- [Locale.fromSubtags]，同时还支持指定 [scriptCode]。

### fromSubtags

```dart
const Locale.fromSubtags({
  String languageCode = 'und',
  String? scriptCode,
  String? countryCode,
})
```

创建一个新的 Locale 对象。

各个具名参数分别指定该 Locale 的各个子标签。

子标签的值*区分大小写*，必须分别根据 CLDR 补充数据的 [language](https://github.com/unicode-org/cldr/blob/master/common/validity/language.xml)、[script](https://github.com/unicode-org/cldr/blob/master/common/validity/script.xml)、[region](https://github.com/unicode-org/cldr/blob/master/common/validity/region.xml) 认定为合法的子标签，分别对应 languageCode、scriptCode、countryCode。

[languageCode] 子标签是可选的：如果没有语言子标签，应省略该参数或设为 "und"。未提供时，[languageCode] 默认为 "und"，即未定义的语言代码。

[countryCode] 子标签是可选的：如果没有国家子标签，应省略该参数，或传入 `null` 而非空字符串。

默认情况下不会检查合法性，但某些方法可能会丢弃非法数据。

## 实例属性

### countryCode

无设置器（no setter）
该 locale 的地区子标签。

此值可以为空，表示未指定地区子标签。

此值应为 [IANA 语言子标签注册表](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry) 中类型为 "region" 的已注册字符串，指定的字符串大小写必须与注册表中的一致。

在注册表中已弃用且存在首选代码的地区子标签，会被改为其首选代码。例如，`const Locale('de', 'DE')` 和 `const Locale('de', 'DD')` 相等，且都具有 [countryCode] `DE`，因为 `DD` 是一个已弃用的语言子标签，已被子标签 `DE` 取代。

另请参阅：

- [Locale.fromSubtags]，描述了创建 [Locale] 对象的约定。

### languageCode

无设置器（no setter）
该 locale 的主要语言子标签。

此值不能为空，可以是 'und'，表示"未定义"。

此值应为 [IANA 语言子标签注册表](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry) 中类型为 "language" 的已注册字符串，指定的字符串大小写必须与注册表中的一致。

在注册表中已弃用且存在首选代码的语言子标签，会被改为其首选代码。例如，`const Locale('he')` 和 `const Locale('iw')` 相等，且都具有 [languageCode] `he`，因为 `iw` 是一个已弃用的语言子标签，已被子标签 `he` 取代。

此值必须是 [Unicode CLDR 补充数据](https://github.com/unicode-org/cldr/blob/master/common/validity/language.xml)中列出的合法 Unicode 语言子标签。

另请参阅：

- [Locale.fromSubtags]，描述了创建 [Locale] 对象的约定。

### scriptCode

该 locale 的文字（script）子标签。

此值可以为空，表示未指定文字子标签。

此值必须是 [Unicode CLDR 补充数据](https://github.com/unicode-org/cldr/blob/master/common/validity/script.xml)中列出的合法 Unicode 语言标识符文字子标签。

另请参阅：

- [Locale.fromSubtags]，描述了创建 [Locale] 对象的约定。

## 实例方法

### toLanguageTag

```dart
String toLanguageTag()
```

返回一个语法上合法的 Unicode BCP47 Locale 标识符。

这类标识符的一些示例："en"、"es-419"、"hi-Deva-IN" 和 "zh-Hans-CN"。技术细节参阅 http://www.unicode.org/reports/tr35/。

### toString

```dart
String toString()
```

重写（override）
返回表示该 locale 的一个字符串。

这个标识符恰好是一个以下划线为分隔符的合法 Unicode Locale 标识符，但它仅用于调试目的。如需可解析的结果，请改用 [toLanguageTag]。
