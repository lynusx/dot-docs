---
title: TextOverflow
slug: TextOverflow-enum
---

How overflowing text should be handled.

A [TextOverflow] can be passed to [Text] and [RichText] via their [Text.overflow] and [RichText.overflow] properties respectively.

## 枚举值

### clip
Clip the overflowing text to fix its container.

### fade
Fade the overflowing text to transparent.

### ellipsis
Use an ellipsis to indicate that the text has overflowed.

### visible
Render overflowing text outside of its container.

