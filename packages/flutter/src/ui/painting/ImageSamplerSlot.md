---
title: ImageSamplerSlot
slug: ImageSamplerSlot-class
---

对着色器图像采样器的一个绑定。对此对象调用 [set] 会更新该采样器绑定的图像。

## 实例属性

### name

所绑定 uniform 的名称。

### shaderIndex

无设置器（no setter）
仅用于测试可见（VisibleForTesting）：这是在 [FragmentShader.setImageSampler] 中用于此采样器的索引。

## 实例方法

### set

```dart
void set(Image val)
```

为与此槽位关联的绑定采样器设置 [Image] 值。
