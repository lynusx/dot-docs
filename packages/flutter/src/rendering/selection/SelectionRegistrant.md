---
title: SelectionRegistrant
slug: SelectionRegistrant-mixin
---

A mixin to auto-register the mixer to the [registrar].

To use this mixin, the mixer needs to set the [registrar] to the [SelectionRegistrar] it wants to register to.

This mixin only registers the mixer with the [registrar] if the [SelectionGeometry.hasContent] returned by the mixer is true.

## 实例属性

### registrar
no setter
The [SelectionRegistrar] the mixer will be or is registered to.

This [Selectable] only registers the mixer if the [SelectionGeometry.hasContent] returned by the [Selectable] is true.

