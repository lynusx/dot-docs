---
title: AutovalidateMode
slug: AutovalidateMode-enum
---

Used to configure the auto validation of [FormField] and [Form] widgets.

## 枚举值

### disabled
No auto validation will occur.

### always
Used to auto-validate [Form] and [FormField] even without user interaction.

### onUserInteraction
Used to auto-validate [Form] and [FormField] only after each user interaction.

### onUnfocus
Used to auto-validate [Form] and [FormField] only after the field has lost focus.

In order to validate all fields of a [Form] after the first time the user interacts with one, use [always] instead.

### onUserInteractionIfError
Used to auto-validate [Form] and [FormField] after each user interaction, only if the field already has an error.

This is useful for reducing unnecessary validation calls while still ensuring errors are re-checked when the user attempts to fix them.

