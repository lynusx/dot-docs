---
title: MaxLengthEnforcement
slug: MaxLengthEnforcement-enum
---

用于强制执行最大长度限制的几种机制。

[TextField] 用它来指定 [TextField.maxLength] 应如何应用。

{@template flutter.services.textFormatter.maxLengthEnforcement}

### [MaxLengthEnforcement.enforced] 与

[MaxLengthEnforcement.truncateAfterCompositionEnds] 的对比

[MaxLengthEnforcement.enforced] 和 [MaxLengthEnforcement.truncateAfterCompositionEnds] 都能确保文本的最终长度不超过指定的最大长度。区别在于，[MaxLengthEnforcement.enforced] 会截断所有文本，而 [MaxLengthEnforcement.truncateAfterCompositionEnds] 则允许组字中的文本超出限制。在某些平台上，允许这类"占位"组字文本超出限制，能为通过拼音键盘组字输入表意文字（例如 CJK 字符）提供更好的用户体验。

有些输入法（例如 Android 上的 Gboard）即使对拉丁字符也会触发文本组字，这种情况下，用 [MaxLengthEnforcement.enforced] 截断这些组字字符可能才是最佳体验。

在严格只支持一小部分字符的字段中（例如验证码字段），[MaxLengthEnforcement.enforced] 可能会带来最佳体验。
{@endtemplate}

另请参阅：

- [TextField.maxLengthEnforcement]，与 [TextField.maxLength] 搭配使用，用于限制用户输入的长度。[TextField] 还提供了字符计数器，以提供视觉反馈。

## 枚举值

### none

不对编辑值施加任何限制。允许超出最大长度。

### enforced

即使文本存在尚未完成的组字区域，也要防止输入长度超过最大长度。

### truncateAfterCompositionEnds

即使当前值已达到最大长度限制，只要仍处于组字状态，用户依然可以继续输入文本。组字结束后，该值会被截断。
