---
title: UniformVec3Slot
slug: UniformVec3Slot-class
---

对一个 vec3 类型 uniform 的绑定。对此对象调用 [set] 会更新该 uniform 的值。

示例：

```dart
void updateShader(ui.FragmentShader shader, double time) {
  shader.getUniformVec3('uScaledTime').set(time, time*0.1, time*0.01);
}
```

另请参阅：[FragmentShader.getUniformVec3]——[UniformVec3Slot] 实例的获取方式。

## 实例方法

### set

```dart
void set(double x, double y, double z)
```

设置所绑定 uniform 的 float 值。
