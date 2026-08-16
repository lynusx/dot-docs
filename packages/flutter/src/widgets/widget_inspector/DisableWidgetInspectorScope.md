---
title: DisableWidgetInspectorScope
slug: DisableWidgetInspectorScope-class
---

为某个 [Widget] 子树禁用 Flutter DevTools 组件检查器（Widget Inspector）。

这在那些额外信息可能会让终端用户感到困惑的场景中，用于隐藏组件的实现细节非常有用。例如，某个组件预览器可能会展示用户自定义组件的多个预览，并决定在检查器中只展示这些用户自定义组件，而隐藏预览器中用于承载这些组件的脚手架结构。

另请参阅：

- [EnableWidgetInspectorScope]：用于为某个组件子树启用检查器的组件。
- [WidgetInspector]：用于为某个组件子树提供检查器支持的组件。

## 构造函数

### new

```dart
const DisableWidgetInspectorScope({Key? key, required Widget child})
```

为以 [child] 为根的 [Widget] 子树禁用 Flutter DevTools 组件检查器。
