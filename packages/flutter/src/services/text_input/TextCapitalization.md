---
title: TextCapitalization
slug: TextCapitalization-enum
---

配置平台键盘选择大写还是小写键盘的方式。

仅支持文本键盘，其他类型的键盘将忽略此配置。大小写处理会感知区域设置（locale）。

## 枚举值

### words

默认对每个单词的首字母使用大写键盘。

对应 Android 上的 `InputType.TYPE_TEXT_FLAG_CAP_WORDS`，以及 iOS 上的 `UITextAutocapitalizationTypeWords`。

### sentences

默认对每个句子的首字母使用大写键盘。

对应 Android 上的 `InputType.TYPE_TEXT_FLAG_CAP_SENTENCES`，以及 iOS 上的 `UITextAutocapitalizationTypeSentences`。

### characters

默认对每个字符都使用大写键盘。

对应 Android 上的 `InputType.TYPE_TEXT_FLAG_CAP_CHARACTERS`，以及 iOS 上的 `UITextAutocapitalizationTypeAllCharacters`。

### none

默认使用小写键盘。
