---
title: AutofillContextAction
slug: AutofillContextAction-enum
---

Predefined autofill context clean up actions.

## 枚举值

### commit
Destroys the current autofill context after informing the platform to save the user input from it.

Corresponds to calling [TextInput.finishAutofillContext] with `shouldSave == true`.

### cancel
Destroys the current autofill context without saving the user input.

Corresponds to calling [TextInput.finishAutofillContext] with `shouldSave == false`.

