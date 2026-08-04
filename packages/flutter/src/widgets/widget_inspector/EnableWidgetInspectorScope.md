---
title: EnableWidgetInspectorScope
slug: EnableWidgetInspectorScope-class
---

Enables the Flutter DevTools Widget Inspector for a [Widget] subtree.

The widget inspector is enabled by default, so this widget is only useful if it is a descendant of [DisableWidgetInspectorScope] in the widget tree.

See also:

- [DisableWidgetInspectorScope], the widget used to disable the inspector for a widget subtree.
- [WidgetInspector], the widget used to provide inspector support for a widget subtree.

## 构造函数

### new

```dart
const EnableWidgetInspectorScope({Key? key, required Widget child})
```

Enables the Flutter DevTools Widget Inspector for the [Widget] subtree rooted at [child].

