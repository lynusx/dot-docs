---
title: SearchController
slug: SearchController-class
---

A controller to manage a search view created by [SearchAnchor].

A [SearchController] is used to control a menu after it has been created, with methods such as [openView] and [closeView]. It can also control the text in the input field.

To observe open/close state changes of search view, provide [SearchAnchor.viewOnOpen] and/or [SearchAnchor.viewOnClose] callbacks.

See also:

- [SearchAnchor], a widget that defines a region that opens a search view.
- [TextEditingController], A controller for an editable text field.

## 实例属性

### isAttached

no setter
Whether this controller has associated search anchor.

### isOpen

no setter
Whether or not the associated search view is currently open.

## 实例方法

### closeView

```dart
void closeView(String? selectedText)
```

Close the search view that this search controller is associated with.

If `selectedText` is given, then the text value of the controller is set to `selectedText`.

### openView

```dart
void openView()
```

Opens the search view that this controller is associated with.
