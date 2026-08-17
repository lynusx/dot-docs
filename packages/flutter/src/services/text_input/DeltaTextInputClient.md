---
title: DeltaTextInputClient
slug: DeltaTextInputClient-mixin
---

一个接口，用于从 [TextInput] 接收细粒度的信息。

另请参阅：

- [TextInput.attach]
- [TextInputConfiguration]，若要选择接收来自平台 [TextInput] 的 [TextEditingDelta]，必须将 [TextInputConfiguration.enableDeltaModel] 设为 true。

## 实例方法

### updateEditingValueWithDeltas

```dart
void updateEditingValueWithDeltas(
  List<TextEditingDelta> textEditingDeltas,
)
```

请求此客户端应用从引擎接收到的增量，以更新其编辑状态。

这组 [TextEditingDelta] 会被视为将要应用到客户端编辑状态上的一系列变更。变更既可以是对原始文本值的修改，也可以是对选区和（或）组字区域的更新。

{@tool snippet}
下面这个示例展示了此方法的一种可能实现。

```dart
class MyClient with DeltaTextInputClient {
  TextEditingValue? _localValue;

  @override
  void updateEditingValueWithDeltas(List<TextEditingDelta> textEditingDeltas) {
    if (_localValue == null) {
      return;
    }
    TextEditingValue newValue = _localValue!;
    for (final TextEditingDelta delta in textEditingDeltas) {
      newValue = delta.apply(newValue);
    }
    _localValue = newValue;
  }

  // ...
}
```
{@end-tool}

