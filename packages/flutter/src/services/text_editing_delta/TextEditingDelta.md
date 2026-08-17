---
title: TextEditingDelta
slug: TextEditingDelta-class
---

一种结构，表示文本编辑操作对编辑状态所产生的一次细粒度变更。

另请参阅：

- [TextEditingDeltaInsertion]，表示插入操作的增量。
- [TextEditingDeltaDeletion]，表示删除操作的增量。
- [TextEditingDeltaReplacement]，表示替换操作的增量。
- [TextEditingDeltaNonTextUpdate]，表示选区和（或）组字区域发生更新的增量。
- [TextInputConfiguration]，若要让 [DeltaTextInputClient] 选择接收 [TextEditingDelta]，必须将 [TextInputConfiguration.enableDeltaModel] 设为 true。

## 构造函数

### new

```dart
const TextEditingDelta({
  required String oldText,
  required TextSelection selection,
  required TextRange composing,
})
```

为编辑状态的某次变更创建一个增量。

### fromJSON

```dart
TextEditingDelta.fromJSON(Map<String, dynamic> encoded)
```

根据引擎发送过来的值推断增量的类型，从一个 JSON 对象创建此类的实例。

## 实例属性

### composing

增量应用之后，仍处于组字状态的文本范围。

### oldText

增量发生之前的旧文本状态。

### selection

增量应用之后，当前被选中的文本范围。

## 实例方法

### apply

```dart
TextEditingValue apply(TextEditingValue value)
```

此方法接收给定的 [TextEditingValue]，将该 [TextEditingDelta] 实例应用到其上，并返回一个新的 [TextEditingValue]。
