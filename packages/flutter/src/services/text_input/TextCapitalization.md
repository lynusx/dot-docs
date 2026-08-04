---
title: TextCapitalization
slug: TextCapitalization-enum
---

Configures how the platform keyboard will select an uppercase or lowercase keyboard.

Only supports text keyboards, other keyboard types will ignore this configuration. Capitalization is locale-aware.

## 枚举值

### words
Defaults to an uppercase keyboard for the first letter of each word.

Corresponds to `InputType.TYPE_TEXT_FLAG_CAP_WORDS` on Android, and `UITextAutocapitalizationTypeWords` on iOS.

### sentences
Defaults to an uppercase keyboard for the first letter of each sentence.

Corresponds to `InputType.TYPE_TEXT_FLAG_CAP_SENTENCES` on Android, and `UITextAutocapitalizationTypeSentences` on iOS.

### characters
Defaults to an uppercase keyboard for each character.

Corresponds to `InputType.TYPE_TEXT_FLAG_CAP_CHARACTERS` on Android, and `UITextAutocapitalizationTypeAllCharacters` on iOS.

### none
Defaults to a lowercase keyboard.

