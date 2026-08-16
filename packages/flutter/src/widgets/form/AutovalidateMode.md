---
title: AutovalidateMode
slug: AutovalidateMode-enum
---

用于配置 [FormField] 和 [Form] 组件的自动校验。

## 枚举值

### disabled

不会发生自动校验。

### always

用于自动校验 [Form] 和 [FormField]，即使没有用户交互也会进行。

### onUserInteraction

仅在每次用户交互后自动校验 [Form] 和 [FormField]。

### onUnfocus

仅在字段失去焦点后自动校验 [Form] 和 [FormField]。

如果希望在用户第一次与某个字段交互后就校验 [Form] 的所有字段，请改用 [always]。

### onUserInteractionIfError

在每次用户交互后自动校验 [Form] 和 [FormField]，但仅当该字段已经存在错误时才会这样做。

这有助于减少不必要的校验调用，同时仍能确保用户尝试修正错误时会重新检查。
