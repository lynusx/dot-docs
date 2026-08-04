---
title: WidgetsLocalizations
slug: WidgetsLocalizations-class
---

Interface for localized resource values for the lowest levels of the Flutter framework.

This class also maps locales to a specific [Directionality] using the [textDirection] property.

See also:

- [DefaultWidgetsLocalizations], which implements this interface and supports a variety of locales.

## 静态方法

### of

```dart
WidgetsLocalizations of(BuildContext context)
```

The `WidgetsLocalizations` from the closest [Localizations] instance that encloses the given context.

This method is just a convenient shorthand for: `Localizations.of<WidgetsLocalizations>(context, WidgetsLocalizations)!`.

References to the localized resources defined by this class are typically written in terms of this method. For example:

```dart
textDirection: WidgetsLocalizations.of(context).textDirection,
```

## 实例属性

### copyButtonLabel
no setter
Label for "copy" edit buttons and menu items.

### cutButtonLabel
no setter
Label for "cut" edit buttons and menu items.

### lookUpButtonLabel
no setter
Label for "look up" edit buttons and menu items.

### noResultsFound
no setter
The semantics label used for [RawAutocomplete] when the options list goes from non-empty to empty.

### pasteButtonLabel
no setter
Label for "paste" edit buttons and menu items.

### radioButtonUnselectedLabel
no setter
The accessibility hint for an unselected radio button.

### reorderItemDown
no setter
The semantics label used for [SliverReorderableList] to reorder an item in the list one space down the list.

### reorderItemLeft
no setter
The semantics label used for [SliverReorderableList] to reorder an item in the list one space left in the list.

### reorderItemRight
no setter
The semantics label used for [SliverReorderableList] to reorder an item in the list one space right in the list.

### reorderItemToEnd
no setter
The semantics label used for [SliverReorderableList] to reorder an item in the list to the end of the list.

### reorderItemToStart
no setter
The semantics label used for [SliverReorderableList] to reorder an item in the list to the start of the list.

### reorderItemUp
no setter
The semantics label used for [SliverReorderableList] to reorder an item in the list one space up the list.

### searchResultsFound
no setter
The semantics label used for [RawAutocomplete] when the options list goes from empty to non-empty.

### searchWebButtonLabel
no setter
Label for "search web" edit buttons and menu items.

### selectAllButtonLabel
no setter
Label for "select all" edit buttons and menu items.

### shareButtonLabel
no setter
Label for "share" edit buttons and menu items.

### textDirection
no setter
The reading direction for text in this locale.

