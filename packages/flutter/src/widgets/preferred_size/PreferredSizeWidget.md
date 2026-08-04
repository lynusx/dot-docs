---
title: PreferredSizeWidget
slug: PreferredSizeWidget-class
---

An interface for widgets that can return the size this widget would prefer if it were otherwise unconstrained.

There are a few cases, notably [AppBar] and [TabBar], where it would be undesirable for the widget to constrain its own size but where the widget needs to expose a preferred or "default" size. For example a primary [Scaffold] sets its app bar height to the app bar's preferred height plus the height of the system status bar.

Widgets that need to know the preferred size of their child can require that their child implement this interface by using this class rather than [Widget] as the type of their `child` property.

Use [PreferredSize] to give a preferred size to an arbitrary widget.

## 实例属性

### preferredSize
no setter
The size this widget would prefer if it were otherwise unconstrained.

In many cases it's only necessary to define one preferred dimension. For example the [Scaffold] only depends on its app bar's preferred height. In that case implementations of this method can just return `Size.fromHeight(myAppBarHeight)`.

