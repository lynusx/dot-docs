---
title: MaterialStateMouseCursor
slug: MaterialStateMouseCursor-typedef
---

```dart
@Deprecated(
  'Use WidgetStateMouseCursor instead. '
  'Moved to the Widgets layer to make code available outside of Material. '
  'This feature was deprecated after v3.19.0-0.3.pre.',
)
typedef MaterialStateMouseCursor = WidgetStateMouseCursor
```

定义一个 [MouseCursor]，其值取决于一组表示组件交互状态的 [MaterialState]。

当组件支持的交互操作会随其状态变化时，这种 [MouseCursor] 就很有用。例如，鼠标指针悬停在禁用的 [ListTile] 上时不应显示 [SystemMouseCursors.click]，因为禁用的 list tile 不响应鼠标点击。[ListTile] 的默认鼠标光标是 [MaterialStateMouseCursor.clickable]，当按钮被禁用时会解析为 [SystemMouseCursors.basic]。

要使用 [MaterialStateMouseCursor]，应创建 [MaterialStateMouseCursor] 的子类，并实现抽象方法 `resolve`。

<callout-box>

此示例定义了一个鼠标光标，当其组件被禁用时会解析为 [SystemMouseCursors.forbidden]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/material_state/material_state_mouse_cursor.0.dart#body}

</callout-box>

此类只能用于文档中明确说明接受 [MaterialStateMouseCursor] 的参数，否则只会使用默认状态。

另请参阅：

- [WidgetStateMouseCursor]，非 Material 版本，可与 `MaterialStateMouseCursor` 互换使用。
- [MouseCursor]，关于鼠标光标系统的介绍。
- [SystemMouseCursors]，定义了原生平台支持的光标。
