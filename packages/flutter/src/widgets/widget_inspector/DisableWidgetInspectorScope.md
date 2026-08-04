---
title: DisableWidgetInspectorScope
slug: DisableWidgetInspectorScope-class
---

Disables the Flutter DevTools Widget Inspector for a [Widget] subtree.

This is useful for hiding implementation details of widgets in contexts where the additional information may be confusing to end users. For example, a widget previewer may display multiple previews of user defined widgets and decide to only display the user defined widgets in the inspector while hiding the scaffolding used to host the widgets in the previewer.

See also:

- [EnableWidgetInspectorScope], the widget used to enable the inspector for a widget subtree.
- [WidgetInspector], the widget used to provide inspector support for a widget subtree.

## 构造函数

### new

```dart
const DisableWidgetInspectorScope({Key? key, required Widget child})
```

Disables the Flutter DevTools Widget Inspector for the [Widget] subtree rooted at [child].

