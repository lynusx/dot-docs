---
title: AutofillClient
slug: AutofillClient-class
---

An object that represents an autofillable input field in the autofill workflow.

An [AutofillClient] provides autofill-related information of the input field it represents to the platform, and consumes autofill inputs from the platform.

## 实例属性

### autofillId
no setter
The unique identifier of this [AutofillClient].

The identifier must not be changed.

### textInputConfiguration
no setter
The [TextInputConfiguration] that describes this [AutofillClient].

In order to participate in autofill, its [TextInputConfiguration.autofillConfiguration] must not be null.

## 实例方法

### autofill

```dart
void autofill(TextEditingValue newEditingValue)
```

Requests this [AutofillClient] update its [TextEditingValue] to the given value.

