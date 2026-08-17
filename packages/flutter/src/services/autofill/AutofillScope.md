---
title: AutofillScope
slug: AutofillScope-class
---

一个有序分组，组内的 [AutofillClient] 在逻辑上相互关联。

{@template flutter.services.AutofillScope}
同一个 [AutofillScope] 内的 [AutofillClient] 在自动填充期间与其他输入字段是隔离的。也就是说，当一个可自动填充的 [TextInputClient] 获得焦点时，只有同一个 [AutofillScope] 内的 [AutofillClient] 才对自动填充服务可见，且顺序与它们在 [AutofillScope.autofillClients] 中出现的顺序一致。

[AutofillScope] 还允许 [TextInput] 通过调用 [AutofillScope.getAutofillClient]，将来自平台的自动填充值重定向到具有给定标识符的 [AutofillClient]。

未绑定到任何 [AutofillScope] 的 [AutofillClient] 只有在自动填充是由其自身的 [TextInputClient] 直接触发时才会参与自动填充。
{@endtemplate}

## 实例属性

### autofillClients

no setter
当前绑定到此 [AutofillScope] 的 [AutofillClient] 集合。

此列表中的每个 [AutofillClient] 都必须已启用自动填充（即其 [AutofillClient.textInputConfiguration] 必须具有非空的 [AutofillConfiguration]）。

## 实例方法

### attach

```dart
TextInputConnection attach(
  TextInputClient trigger,
  TextInputConfiguration configuration,
)
```

允许一个 [TextInputClient] 附加到此作用域。当 [TextInputClient] 希望参与自动填充时，应调用此方法而不是 [TextInput.attach]。

### getAutofillClient

```dart
AutofillClient? getAutofillClient(String autofillId)
```

在此 [AutofillScope] 中获取与给定 [autofillId] 关联的 [AutofillScope]。

如果没有匹配的 [AutofillClient]，则返回 null。
