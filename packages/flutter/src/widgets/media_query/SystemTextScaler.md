---
title: SystemTextScaler
slug: SystemTextScaler-class
---

A [TextScaler] that reflects the user's font scale preferences from the platform's accessibility settings.

## 实例属性

### textScaleFactor
override
A value that represents the current user preference for the scaling factor for fonts.

This numeric value is typically used to compare [SystemTextScaler]s. Two [SystemTextScaler] instances with the same [textScaleFactor] are considered equal as their [scale] methods produce the same output when given the same input font size. However, [textScaleFactor] should not be used in arithmetic operations.

