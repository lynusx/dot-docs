---
title: TextInputType
slug: TextInputType-class
---

The type of information for which to optimize the text input control.

On Android, behavior may vary across device and keyboard provider.

This class stays as close to `Enum` interface as possible, and allows for additional flags for some input types. For example, numeric input can specify whether it supports decimal numbers and/or signed numbers.

## 构造函数

### numberWithOptions

```dart
const TextInputType.numberWithOptions({
  bool? signed = false,
  bool? decimal = false,
})
```

Optimize for numerical information.

Requests a numeric keyboard with additional settings. The [signed] and [decimal] parameters are optional.

## 静态属性

### datetime
Optimize for date and time information.

On iOS, requests the default keyboard.

On Android, requests a keyboard with ready access to the number keys, ":", and "-".

### emailAddress
Optimize for email addresses.

Requests a keyboard with ready access to the "@" and "." keys.

### multiline
Optimize for multiline textual information.

Requests the default platform keyboard, but accepts newlines when the enter key is pressed. This is the input type used for all multiline text fields.

### name
Optimized for a person's name.

On iOS, requests the [UIKeyboardType.namePhonePad](https://developer.apple.com/documentation/uikit/uikeyboardtype/namephonepad) keyboard, a keyboard optimized for entering a person’s name or phone number. Does not support auto-capitalization.

On Android, requests a keyboard optimized for [TYPE_TEXT_VARIATION_PERSON_NAME](https://developer.android.com/reference/android/text/InputType#TYPE_TEXT_VARIATION_PERSON_NAME).

### none
Prevent the OS from showing the on-screen virtual keyboard.

### number
Optimize for unsigned numerical information without a decimal point.

Requests a default keyboard with ready access to the number keys. Additional options, such as decimal point and/or positive/negative signs, can be requested using [TextInputType.numberWithOptions].

### phone
Optimize for telephone numbers.

Requests a keyboard with ready access to the number keys, "*", and "#".

### streetAddress
Optimized for postal mailing addresses.

On iOS, requests the default keyboard.

On Android, requests a keyboard optimized for [TYPE_TEXT_VARIATION_POSTAL_ADDRESS](https://developer.android.com/reference/android/text/InputType#TYPE_TEXT_VARIATION_POSTAL_ADDRESS).

### text
Optimize for textual information.

Requests the default platform keyboard.

### twitter
Optimized for social media.

Requests a keyboard that includes keys useful for handles and tags.

On iOS, requests a default keyboard with ready access to the "@" and "#" keys.

On Android this is remapped to the [emailAddress] keyboard type as it always shows the "@" key.

### url
Optimize for URLs.

Requests a keyboard with ready access to the "/" and "." keys.

### values
All possible enum values.

### visiblePassword
Optimize for passwords that are visible to the user.

Requests a keyboard with ready access to both letters and numbers.

### webSearch
Optimized for web searches.

Requests a keyboard that includes keys useful for web searches as well as URLs.

On iOS, requests a default keyboard with ready access to the "." key. In contrast to [url], a space bar is available.

On Android this is remapped to the [url] keyboard type as it always shows a space bar.

## 实例属性

### decimal
The number is decimal, allowing a decimal point to provide fractional.

This flag is only used for the [number] input type, otherwise `null`. Use `const TextInputType.numberWithOptions(decimal: true)` to set this.

### index
Enum value index, corresponds to one of the [values].

### signed
The number is signed, allowing a positive or negative sign at the start.

This flag is only used for the [number] input type, otherwise `null`. Use `const TextInputType.numberWithOptions(signed: true)` to set this.

## 实例方法

### toJson

```dart
Map<String, dynamic> toJson()
```

Returns a representation of this object as a JSON object.

