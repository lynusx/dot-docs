---
title: FormFieldValidator
slug: FormFieldValidator-typedef
---

```dart
typedef FormFieldValidator<T> = String? Function(T? value)
```

用于校验表单字段的函数签名。

若输入无效，返回要显示的错误字符串；否则返回 null。

由 [FormField.validator] 使用。
