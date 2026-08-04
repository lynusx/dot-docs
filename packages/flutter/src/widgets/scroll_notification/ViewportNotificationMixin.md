---
title: ViewportNotificationMixin
slug: ViewportNotificationMixin-mixin
---

Mixin for [Notification]s that track how many [RenderAbstractViewport] they have bubbled through.

This is used by [ScrollNotification] and [OverscrollIndicatorNotification].

## 实例属性

### depth
no setter
The number of viewports that this notification has bubbled through.

Typically listeners only respond to notifications with a [depth] of zero.

Specifically, this is the number of [Widget]s representing [RenderAbstractViewport] render objects through which this notification has bubbled.

