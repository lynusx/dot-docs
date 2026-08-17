---
title: AutofillClient
slug: AutofillClient-class
---

一个代表自动填充工作流中可自动填充输入字段的对象。

[AutofillClient] 会将其所代表的输入字段的自动填充相关信息提供给平台，并接收来自平台的自动填充输入。

## 实例属性

### autofillId

no setter
此 [AutofillClient] 的唯一标识符。

该标识符不得更改。

### textInputConfiguration

no setter
描述此 [AutofillClient] 的 [TextInputConfiguration]。

要参与自动填充，其 [TextInputConfiguration.autofillConfiguration] 不能为 null。

## 实例方法

### autofill

```dart
void autofill(TextEditingValue newEditingValue)
```

请求此 [AutofillClient] 将其 [TextEditingValue] 更新为给定的值。
