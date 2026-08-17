---
title: UniformFloatSlot
slug: UniformFloatSlot-class
---

对一个 float 类型 uniform 的绑定。对此对象调用 [set] 会更新该 float uniform 的值。

示例：

```dart
void updateShader(ui.FragmentShader shader) {
  shader.getUniformFloat('uColor', 0).set(1.0);
  shader.getUniformFloat('uColor', 1).set(0.0);
  shader.getUniformFloat('uColor', 2).set(0.0);
}
```

另请参阅：[FragmentShader.getUniformFloat]——[UniformFloatSlot] 实例的获取方式。

## 实例属性

### index

在所绑定 uniform 中的偏移量。例如，`.y` 对应 1，`.b` 对应 2。

### name

所绑定 uniform 的名称。

### shaderIndex

无设置器（no setter）
仅用于测试可见（VisibleForTesting）：这是在 [FragmentShader.setFloat] 中用于此 uniform 的索引。

## 实例方法

### set

```dart
void set(double val)
```

设置所绑定 uniform 的 float 值。
