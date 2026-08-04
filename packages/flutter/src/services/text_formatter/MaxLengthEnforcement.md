---
title: MaxLengthEnforcement
slug: MaxLengthEnforcement-enum
---

Mechanisms for enforcing maximum length limits.

This is used by [TextField] to specify how the [TextField.maxLength] should be applied.

{@template flutter.services.textFormatter.maxLengthEnforcement}
### [MaxLengthEnforcement.enforced] versus
[MaxLengthEnforcement.truncateAfterCompositionEnds]

Both [MaxLengthEnforcement.enforced] and [MaxLengthEnforcement.truncateAfterCompositionEnds] make sure the final length of the text does not exceed the max length specified. The difference is that [MaxLengthEnforcement.enforced] truncates all text while [MaxLengthEnforcement.truncateAfterCompositionEnds] allows composing text to exceed the limit. Allowing this "placeholder" composing text to exceed the limit may provide a better user experience on some platforms for entering ideographic characters (e.g. CJK characters) via composing on phonetic keyboards.

Some input methods (Gboard on Android for example) initiate text composition even for Latin characters, in which case the best experience may be to truncate those composing characters with [MaxLengthEnforcement.enforced].

In fields that strictly support only a small subset of characters, such as verification code fields, [MaxLengthEnforcement.enforced] may provide the best experience.
{@endtemplate}

See also:

- [TextField.maxLengthEnforcement] which is used in conjunction with [TextField.maxLength] to limit the length of user input. [TextField] also provides a character counter to provide visual feedback.

## 枚举值

### none
No enforcement applied to the editing value. It's possible to exceed the max length.

### enforced
Keep the length of the text input from exceeding the max length even when the text has an unfinished composing region.

### truncateAfterCompositionEnds
Users can still input text if the current value is composing even after reaching the max length limit. After composing ends, the value will be truncated.

