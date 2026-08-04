---
title: UniformFloatSlot
slug: UniformFloatSlot-class
---

A binding to a uniform of type float. Calling [set] on this object updates a float uniform's value.

Example:

```dart
void updateShader(ui.FragmentShader shader) {
  shader.getUniformFloat('uColor', 0).set(1.0);
  shader.getUniformFloat('uColor', 1).set(0.0);
  shader.getUniformFloat('uColor', 2).set(0.0);
}
```

See also: [FragmentShader.getUniformFloat] - How [UniformFloatSlot] instances are acquired.

## 实例属性

### index
The offset into the bound uniform. For example, 1 for `.y` or 2 for `.b`.

### name
The name of the bound uniform.

### shaderIndex
no setter
VisibleForTesting: This is the index one would use with [FragmentShader.setFloat] for this uniform.

## 实例方法

### set

```dart
void set(double val)
```

Set the float value of the bound uniform.

