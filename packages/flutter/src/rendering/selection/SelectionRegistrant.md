---
title: SelectionRegistrant
slug: SelectionRegistrant-mixin
---

一个混入（mixin），用于将混入者自动注册到 [registrar]。

要使用此混入，混入者需要将 [registrar] 设置为其想要注册的 [SelectionRegistrar]。

只有当混入者返回的 [SelectionGeometry.hasContent] 为 true 时，此混入才会将混入者注册到 [registrar]。

## 实例属性

### registrar

无设置器
混入者将要注册或已经注册到的 [SelectionRegistrar]。

只有当此 [Selectable] 返回的 [SelectionGeometry.hasContent] 为 true 时，才会注册该混入者。
