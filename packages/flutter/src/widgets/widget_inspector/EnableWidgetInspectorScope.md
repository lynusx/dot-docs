---
title: EnableWidgetInspectorScope
slug: EnableWidgetInspectorScope-class
---

为某个 [Widget] 子树启用 Flutter DevTools 组件检查器。

组件检查器默认是启用的，因此只有当该组件在组件树中是 [DisableWidgetInspectorScope] 的后代时，这个组件才有意义。

另请参阅：

- [DisableWidgetInspectorScope]：用于为某个组件子树禁用检查器的组件。
- [WidgetInspector]：用于为某个组件子树提供检查器支持的组件。

## 构造函数

### new

```dart
const EnableWidgetInspectorScope({Key? key, required Widget child})
```

为以 [child] 为根的 [Widget] 子树启用 Flutter DevTools 组件检查器。
