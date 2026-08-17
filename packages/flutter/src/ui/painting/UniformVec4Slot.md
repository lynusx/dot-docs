---
title: UniformVec4Slot
slug: UniformVec4Slot-class
---

对一个 vec4 类型 uniform 的绑定。对此对象调用 [set] 会更新该 uniform 的值。

示例：

```dart
void updateShader(ui.FragmentShader shader) {
  shader.getUniformVec4('uColor').set(1.0, 0.0, 1.0, 1.0);
}
```

另请参阅：[FragmentShader.getUniformVec4]——[UniformVec4Slot] 实例的获取方式。

## 实例方法

### set

```dart
void set(double x, double y, double z, double w)
```

设置所绑定 uniform 的 float 值。
