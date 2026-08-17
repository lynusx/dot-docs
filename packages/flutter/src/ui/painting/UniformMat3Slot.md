---
title: UniformMat3Slot
slug: UniformMat3Slot-class
---

对一个 mat3 类型 uniform 的绑定。对此对象调用 [set] 会更新该 uniform 的值。

示例：

```dart
void updateShader(ui.FragmentShader shader) {
  shader.getUniformMat3('uIdentity').set(
    1.0, 0.0, 0.0,
    0.0, 1.0, 0.0,
    0.0, 0.0, 1.0
  );
}
```

另请参阅：[FragmentShader.getUniformMat3]——[UniformMat3Slot] 实例的获取方式。

## 实例方法

### set

```dart
void set(
  double m00,
  double m01,
  double m02,
  double m10,
  double m11,
  double m12,
  double m20,
  double m21,
  double m22,
)
```

按行主序设置该矩阵的 float 值。
