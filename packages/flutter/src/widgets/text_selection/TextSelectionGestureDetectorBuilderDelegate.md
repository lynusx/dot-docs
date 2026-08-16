---
title: TextSelectionGestureDetectorBuilderDelegate
slug: TextSelectionGestureDetectorBuilderDelegate-class
---

[TextSelectionGestureDetectorBuilder] 的委托接口。

该接口通常由包裹 [EditableText] 的文本框实现的 [State] 实现，以便它们能够使用 [TextSelectionGestureDetectorBuilder] 为自己的 [EditableText] 构建 [TextSelectionGestureDetector]。该委托为构建器提供有关文本框当前状态的信息。构建器据此为手势检测器添加正确的手势处理程序。

另请参阅：

- [TextField]，为 Material 文本框实现了该委托。
- [CupertinoTextField]，为 Cupertino 文本框实现了该委托。

## 实例属性

### editableTextKey

无 setter
指向 [EditableText] 的 [GlobalKey]，[TextSelectionGestureDetectorBuilder] 将为其构建 [TextSelectionGestureDetector]。

### forcePressEnabled

无 setter
文本框是否应响应强按压。

### selectionEnabled

无 setter
用户是否可以在文本框中选择文本。
