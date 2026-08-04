---
title: ImageSamplerSlot
slug: ImageSamplerSlot-class
---

A binding to a shader's image sampler. Calling [set] on this object updates a sampler's bound image.

## 实例属性

### name
The name of the bound uniform.

### shaderIndex
no setter
VisibleForTesting: This is the index one would use with [FragmentShader.setImageSampler] for this sampler.

## 实例方法

### set

```dart
void set(Image val)
```

Set the [Image] value for the bound sampler associated with this slot.

