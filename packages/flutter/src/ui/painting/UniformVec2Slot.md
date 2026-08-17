---
title: UniformVec2Slot
slug: UniformVec2Slot-class
---

对一个 vec2 类型 uniform 的绑定。对此对象调用 [set] 会更新该 uniform 的值。

示例：

```dart
void updateShader(ui.FragmentShader shader) {
  shader.getUniformVec2('uSize').set(100, 100);
}
```

另请参阅：[FragmentShader.getUniformVec2]——[UniformVec2Slot] 实例的获取方式。

## 实例方法

### set

```dart
void set(double x, double y)
```

设置所绑定 uniform 的 float 值。
