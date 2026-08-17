---
title: UniformMat4Slot
slug: UniformMat4Slot-class
---

对一个 mat4 类型 uniform 的绑定。对此对象调用 [set] 会更新该 uniform 的值。

示例：

```dart
void updateShader(ui.FragmentShader shader) {
  shader.getUniformMat4('uIdentity').set(
    1.0, 0.0, 0.0, 0.0,
    0.0, 1.0, 0.0, 0.0,
    0.0, 0.0, 1.0, 0.0,
    0.0, 0.0, 0.0, 1.0
  );
}
```

另请参阅：[FragmentShader.getUniformMat4]——[UniformMat4Slot] 实例的获取方式。

## 实例方法

### set

```dart
void set(
  double m00,
  double m01,
  double m02,
  double m03,
  double m10,
  double m11,
  double m12,
  double m13,
  double m20,
  double m21,
  double m22,
  double m23,
  double m30,
  double m31,
  double m32,
  double m33,
)
```

按行主序设置该矩阵的 float 值。
