---
title: TextParentData
slug: TextParentData-class
---

Parent data used by [RenderParagraph] and [RenderEditable] to annotate inline contents (such as [WidgetSpan]s) with.

## 实例属性

### offset
no setter
The offset at which to paint the child in the parent's coordinate system.

A `null` value indicates this inline widget is not laid out. For instance, when the inline widget has never been laid out, or the inline widget is ellipsized away.

### span
The [PlaceholderSpan] associated with this render child.

This field is usually set by a [ParentDataWidget], and is typically not null when `performLayout` is called.

