---
title: SemanticsValidationResult
slug: SemanticsValidationResult-enum
---

The validation result of a form field.

The type, shape, and correctness of the value is specific to the kind of form field used. For example, a phone number text field may check that the value is a properly formatted phone number, and/or that the phone number has the right area code. A group of radio buttons may validate that the user selected at least one radio option.

## 枚举值

### none
The node has no validation information attached to it.

This is the default value. Most semantics nodes do not contain validation information. Typically, only nodes that are part of an input form - text fields, checkboxes, radio buttons, dropdowns - are validated and attach validation results to their corresponding semantics nodes.

### valid
The entered value is valid, and no error should be displayed to the user.

### invalid
The entered value is invalid, and an error message should be communicated to the user.

