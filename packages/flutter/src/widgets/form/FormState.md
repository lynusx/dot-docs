---
title: FormState
slug: FormState-class
---

与一个 [Form] 组件关联的状态。

可以用 [FormState] 对象对作为关联 [Form] 后代的每个 [FormField] 进行 [save]、[reset] 和 [validate]。

通常通过 [Form.of] 获取。

## 实例属性

### fields

无 setter
当前已在此 [Form] 中注册的 [FormFieldState] 对象。

## 实例方法

### clearError

```dart
void clearError()
```

清除此 [Form] 中所有 [FormField] 的校验错误，但不重置它们的值。

另请参阅：

- [FormFieldState.clearError]，它会清除单个表单字段的错误。

### reset

```dart
void reset()
```

将作为此 [Form] 后代的每个 [FormField] 重置回其 [FormField.initialValue]。

会调用 [Form.onChanged] 回调。

如果该表单的 [Form.autovalidateMode] 属性为 [AutovalidateMode.always]，所有字段在重置后都会被重新校验。

### save

```dart
void save()
```

保存作为此 [Form] 后代的每个 [FormField]。

### validate

```dart
bool validate()
```

校验作为此 [Form] 后代的每个 [FormField]，如果没有错误则返回 true。

该表单会重建以反映校验结果。

另请参阅：

- [validateGranularly]，它同样会校验后代 [FormField]，但返回的是存在错误的字段组成的 [Set]。

### validateGranularly

```dart
Set<FormFieldState<Object?>> validateGranularly()
```

校验作为此 [Form] 后代的每个 [FormField]，仅返回无效字段（如果有）对应的 [FormFieldState] 组成的 [Set]。

此方法有助于高亮标出存在错误的字段。

该表单会重建以反映校验结果。

另请参阅：

- [validate]，它同样会校验后代 [FormField]，如果没有错误则返回 true。
