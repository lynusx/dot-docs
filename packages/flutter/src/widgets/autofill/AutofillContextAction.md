---
title: AutofillContextAction
slug: AutofillContextAction-enum
---

预定义的自动填充上下文清理操作。

## 枚举值

### commit

在通知平台保存来自当前自动填充上下文的用户输入后，销毁该上下文。

相当于调用 [TextInput.finishAutofillContext] 并传入 `shouldSave == true`。

### cancel

不保存用户输入，直接销毁当前自动填充上下文。

相当于调用 [TextInput.finishAutofillContext] 并传入 `shouldSave == false`。
