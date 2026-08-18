---
title: OverlayVisibilityMode
slug: OverlayVisibilityMode-enum
---

Visibility of text field overlays based on the state of the current text entry.

Used to toggle the visibility behavior of the optional decorating widgets surrounding the [EditableText] such as the clear text button.

## 枚举值

### never

Overlay will never appear regardless of the text entry state.

### editing

Overlay will only appear when the current text entry is not empty.

This includes prefilled text that the user did not type in manually. But does not include text in placeholders.

### notEditing

Overlay will only appear when the current text entry is empty.

This also includes not having prefilled text that the user did not type in manually. Texts in placeholders are ignored.

### always

Always show the overlay regardless of the text entry state.
