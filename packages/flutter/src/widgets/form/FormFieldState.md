---
title: FormFieldState
slug: FormFieldState-class
---

一个 [FormField] 的当前状态。会被传给 [FormFieldBuilder] 方法，用于构建该表单字段的组件。

## 实例属性

### errorText

无 setter
[FormField.validator] 回调返回的当前校验错误，或通过 [FormField.forceErrorText] 属性手动提供的错误消息。

当调用 [validate] 并触发 [FormField.validator] 回调时，或当 [FormField.forceErrorText] 被直接设为非空值时，此属性会自动更新。

### hasError

无 setter
如果该字段存在任何校验错误，则为 true。

### hasInteractedByUser

无 setter
如果用户修改过此字段的值，返回 true。

只有在 [didChange] 被调用后此值才会变为 true，并在 [reset] 被调用时重置为 false。

### isValid

无 setter
如果当前值有效，则为 true。

这不会设置 [errorText] 或 [hasError]，也不会更新错误显示。

另请参阅：

- [validate]，它可能会更新 [errorText] 和 [hasError]。

- [FormField.forceErrorText]，它同样可能会更新 [errorText] 和 [hasError]。

### value

无 setter
该表单字段的当前值。

## 实例方法

### clearError

```dart
void clearError()
```

清除此字段任何可见的校验错误，但不重置该字段的值。

这会将 [errorText] 设为 null，将 [hasInteractedByUser] 设为 false。

如果使用了 [AutovalidateMode.always]，错误可能会立即重新出现，因为该字段会在下一次构建期间触发新一轮校验。另请参阅：

- [FormState.clearError]，它会清除表单中所有字段的错误。

### didChange

```dart
void didChange(T? value)
```

将此字段的状态更新为新值。适用于响应子组件的变化，例如 [Slider] 的 [Slider.onChanged] 参数。

触发 [Form.onChanged] 回调，并且如果 [Form.autovalidateMode] 为 [AutovalidateMode.always] 或 [AutovalidateMode.onUserInteraction]，会重新校验该表单的所有字段。

### reset

```dart
void reset()
```

将此字段重置为其初始值。

### save

```dart
void save()
```

用当前值调用 [FormField] 的 onSaved 方法。

### setValue

```dart
void setValue(T? value)
```

设置与此表单字段关联的值。

此方法只应由这样的子类调用：它们需要根据组件构建阶段发现的状态变化来更新表单字段的值，而此时禁止调用 `setState`。在所有其他情况下，都应通过调用 [didChange] 来设置该值，这样可以确保 `setState` 会被调用。

### validate

```dart
bool validate()
```

仅当 [FormField.forceErrorText] 为 null 时，才会调用 [FormField.validator] 来设置 [errorText]。当 [FormField.forceErrorText] 不为 null 时，不会调用 [FormField.validator]。

如果没有错误，返回 true。另请参阅：

- [isValid]，它以被动方式获取有效性，而不设置 [errorText] 或 [hasError]。
