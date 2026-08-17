---
title: TextInputType
slug: TextInputType-class
---

文本输入控件要针对哪种类型的信息进行优化。

在 Android 上，行为可能因设备和键盘提供方而异。

此类尽可能贴近 `Enum` 接口，并为某些输入类型提供额外的标志。例如，数字输入可以指定是否支持小数和/或带符号数字。

## 构造函数

### numberWithOptions

```dart
const TextInputType.numberWithOptions({
  bool? signed = false,
  bool? decimal = false,
})
```

针对数字信息进行优化。

请求带有附加设置的数字键盘。[signed] 和 [decimal] 参数是可选的。

## 静态属性

### datetime

针对日期和时间信息进行优化。

在 iOS 上，请求默认键盘。

在 Android 上，请求可直接访问数字键、“:” 和 “-” 的键盘。

### emailAddress

针对邮箱地址进行优化。

请求可直接访问 “@” 和 “.” 键的键盘。

### multiline

针对多行文本信息进行优化。

请求默认的平台键盘，但在按下回车键时接受换行符。这是所有多行文本框使用的输入类型。

### name

针对人名进行优化。

在 iOS 上，请求 [UIKeyboardType.namePhonePad](https://developer.apple.com/documentation/uikit/uikeyboardtype/namephonepad) 键盘，这是一种针对输入人名或电话号码优化的键盘，不支持自动大写。

在 Android 上，请求针对 [TYPE_TEXT_VARIATION_PERSON_NAME](https://developer.android.com/reference/android/text/InputType#TYPE_TEXT_VARIATION_PERSON_NAME) 优化的键盘。

### none

阻止操作系统显示屏幕上的虚拟键盘。

### number

针对无符号、不含小数点的数字信息进行优化。

请求可直接访问数字键的默认键盘。可以使用 [TextInputType.numberWithOptions] 请求诸如小数点和/或正负号之类的附加选项。

### phone

针对电话号码进行优化。

请求可直接访问数字键、“*” 和 “#” 的键盘。

### streetAddress

针对邮政地址进行优化。

在 iOS 上，请求默认键盘。

在 Android 上，请求针对 [TYPE_TEXT_VARIATION_POSTAL_ADDRESS](https://developer.android.com/reference/android/text/InputType#TYPE_TEXT_VARIATION_POSTAL_ADDRESS) 优化的键盘。

### text

针对文本信息进行优化。

请求默认的平台键盘。

### twitter

针对社交媒体进行优化。

请求包含对用户名和标签有用的按键的键盘。

在 iOS 上，请求可直接访问 “@” 和 “#” 键的默认键盘。

在 Android 上，此类型会被重新映射为 [emailAddress] 键盘类型，因为该键盘始终显示 “@” 键。

### url

针对 URL 进行优化。

请求可直接访问 “/” 和 “.” 键的键盘。

### values

所有可能的枚举值。

### visiblePassword

针对对用户可见的密码进行优化。

请求可直接访问字母和数字的键盘。

### webSearch

针对网页搜索进行优化。

请求包含对网页搜索及 URL 都有用的按键的键盘。

在 iOS 上，请求可直接访问 “.” 键的默认键盘。与 [url] 不同的是，此键盘会提供空格键。

在 Android 上，此类型会被重新映射为 [url] 键盘类型，因为该键盘始终显示空格键。

## 实例属性

### decimal

该数字是否为小数，是否允许通过小数点表示分数部分。

此标志仅用于 [number] 输入类型，其他情况下为 `null`。使用 `const TextInputType.numberWithOptions(decimal: true)` 来设置此项。

### index

枚举值的索引，对应 [values] 中的某一个值。

### signed

该数字是否带符号，是否允许在开头带有正号或负号。

此标志仅用于 [number] 输入类型，其他情况下为 `null`。使用 `const TextInputType.numberWithOptions(signed: true)` 来设置此项。

## 实例方法

### toJson

```dart
Map<String, dynamic> toJson()
```

返回此对象表示为 JSON 对象的形式。
