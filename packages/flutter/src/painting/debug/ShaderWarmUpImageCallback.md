---
title: ShaderWarmUpImageCallback
slug: ShaderWarmUpImageCallback-typedef
---

```dart
typedef ShaderWarmUpImageCallback = bool Function(Image image)
```

The signature of [debugCaptureShaderWarmUpImage].

Used by tests to run assertions on the [Image] created by [ShaderWarmUp.execute]. The return value indicates whether the assertions pass or not.

