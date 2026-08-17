---
title: UniformMat2Slot
slug: UniformMat2Slot-class
---

对一个 mat2 类型 uniform 的绑定。对此对象调用 [set] 会更新该 uniform 的值。

示例：

```dart
void updateShader(ui.FragmentShader shader) {
  shader.getUniformMat2('uIdentity').set(
    1.0, 0.0,
    0.0, 1.0
  );
}
```

另请参阅：[FragmentShader.getUniformMat2]——[UniformMat2Slot] 实例的获取方式。

## 实例方法

### set

```dart
void set(double m00, double m01, double m10, double m11)
```

按行主序设置该矩阵的 float 值。
