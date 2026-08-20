---
title: Float32x4
slug: Float32x4-class
---

4 个 32 位浮点值。

Float32x4 在“通道（lane）”中存储 4 个 32 位浮点值，这些通道分别命名为 [x]、[y]、[z] 和 [w]。

可以对一个或多个 `Float32x4` 的多个值执行单一操作，该操作会对操作数的每个通道分别执行对应运算，并生成一个新的 `Float32x4`（或类似的多值类型）作为结果，其中包含每个通道的运算结果。

`Float32x4` 类不能被继承或实现。

## 构造函数

### new

```dart
Float32x4(double x, double y, double z, double w)
```

创建一个 `Float32x4`，其值为各参数的 32 位浮点值。

创建的值的 [Float32x4.x]、[Float32x4.y]、[Float32x4.z] 和 [Float32x4.w] 分别是通过将 [x]、[y]、[z] 和 [w] 参数从 64 位浮点数转换为 32 位浮点数得到的值。

从 64 位浮点数转换为 32 位浮点数会损失明显的精度，即使原始的 64 位浮点值非零且有限，转换结果也可能变为零或无穷大。

### fromFloat64x2

```dart
Float32x4.fromFloat64x2(Float64x2 xy)
```

创建一个 `Float32x4`，其 [x] 和 [y] 通道被设置为来自 [xy] 的值。

创建的值的 [Float32x4.x] 和 [Float32x4.y] 是将 [xy] 的 [Float64x2.x] 和 [Float64x2.y] 通道转换为 32 位浮点值的结果，[Float32x4.z] 和 [Float32x4.w] 通道被设置为零值。

### fromInt32x4Bits

```dart
Float32x4.fromInt32x4Bits(Int32x4 bits)
```

创建一个 `Float32x4`，其 32 位浮点值来自提供的位数据。

创建的值的 [Float32x4.x]、[Float32x4.y]、[Float32x4.z] 和 [Float32x4.w] 分别是 [bits] 中对应通道的位表示所对应的 32 位浮点值。

转换过程对 32 位整数和 32 位浮点数均使用 _平台字节序_。

### splat

```dart
Float32x4.splat(double value)
```

创建一个 `Float32x4`，其四个通道均使用同一个 32 位浮点值。

创建的值的 [Float32x4.x]、[Float32x4.y]、[Float32x4.z] 和 [Float32x4.w] 均相同，都是将 64 位浮点数 [value] 转换为 32 位浮点数得到的值。

从 64 位浮点数转换为 32 位浮点数会损失明显的精度，即使原始的 64 位浮点值非零且有限，转换结果也可能变为零或无穷大。

### zero

```dart
Float32x4.zero()
```

创建一个所有值均为零的 `Float32x4`。

创建的值的 [Float32x4.x]、[Float32x4.y]、[Float32x4.z] 和 [Float32x4.w] 均相同，都是 32 位浮点数的零值。

## 静态属性

### wwww

Shuffle 掩码“wwww”。

用于 [shuffle] 和 [shuffleMix]。

### wwwx

Shuffle 掩码“wwwx”。

用于 [shuffle] 和 [shuffleMix]。

### wwwy

Shuffle 掩码“wwwy”。

用于 [shuffle] 和 [shuffleMix]。

### wwwz

Shuffle 掩码“wwwz”。

用于 [shuffle] 和 [shuffleMix]。

### wwxw

Shuffle 掩码“wwxw”。

用于 [shuffle] 和 [shuffleMix]。

### wwxx

Shuffle 掩码“wwxx”。

用于 [shuffle] 和 [shuffleMix]。

### wwxy

Shuffle 掩码“wwxy”。

用于 [shuffle] 和 [shuffleMix]。

### wwxz

Shuffle 掩码“wwxz”。

用于 [shuffle] 和 [shuffleMix]。

### wwyw

Shuffle 掩码“wwyw”。

用于 [shuffle] 和 [shuffleMix]。

### wwyx

Shuffle 掩码“wwyx”。

用于 [shuffle] 和 [shuffleMix]。

### wwyy

Shuffle 掩码“wwyy”。

用于 [shuffle] 和 [shuffleMix]。

### wwyz

Shuffle 掩码“wwyz”。

用于 [shuffle] 和 [shuffleMix]。

### wwzw

Shuffle 掩码“wwzw”。

用于 [shuffle] 和 [shuffleMix]。

### wwzx

Shuffle 掩码“wwzx”。

用于 [shuffle] 和 [shuffleMix]。

### wwzy

Shuffle 掩码“wwzy”。

用于 [shuffle] 和 [shuffleMix]。

### wwzz

Shuffle 掩码“wwzz”。

用于 [shuffle] 和 [shuffleMix]。

### wxww

Shuffle 掩码“wxww”。

用于 [shuffle] 和 [shuffleMix]。

### wxwx

Shuffle 掩码“wxwx”。

用于 [shuffle] 和 [shuffleMix]。

### wxwy

Shuffle 掩码“wxwy”。

用于 [shuffle] 和 [shuffleMix]。

### wxwz

Shuffle 掩码“wxwz”。

用于 [shuffle] 和 [shuffleMix]。

### wxxw

Shuffle 掩码“wxxw”。

用于 [shuffle] 和 [shuffleMix]。

### wxxx

Shuffle 掩码“wxxx”。

用于 [shuffle] 和 [shuffleMix]。

### wxxy

Shuffle 掩码“wxxy”。

用于 [shuffle] 和 [shuffleMix]。

### wxxz

Shuffle 掩码“wxxz”。

用于 [shuffle] 和 [shuffleMix]。

### wxyw

Shuffle 掩码“wxyw”。

用于 [shuffle] 和 [shuffleMix]。

### wxyx

Shuffle 掩码“wxyx”。

用于 [shuffle] 和 [shuffleMix]。

### wxyy

Shuffle 掩码“wxyy”。

用于 [shuffle] 和 [shuffleMix]。

### wxyz

Shuffle 掩码“wxyz”。

用于 [shuffle] 和 [shuffleMix]。

### wxzw

Shuffle 掩码“wxzw”。

用于 [shuffle] 和 [shuffleMix]。

### wxzx

Shuffle 掩码“wxzx”。

用于 [shuffle] 和 [shuffleMix]。

### wxzy

Shuffle 掩码“wxzy”。

用于 [shuffle] 和 [shuffleMix]。

### wxzz

Shuffle 掩码“wxzz”。

用于 [shuffle] 和 [shuffleMix]。

### wyww

Shuffle 掩码“wyww”。

用于 [shuffle] 和 [shuffleMix]。

### wywx

Shuffle 掩码“wywx”。

用于 [shuffle] 和 [shuffleMix]。

### wywy

Shuffle 掩码“wywy”。

用于 [shuffle] 和 [shuffleMix]。

### wywz

Shuffle 掩码“wywz”。

用于 [shuffle] 和 [shuffleMix]。

### wyxw

Shuffle 掩码“wyxw”。

用于 [shuffle] 和 [shuffleMix]。

### wyxx

Shuffle 掩码“wyxx”。

用于 [shuffle] 和 [shuffleMix]。

### wyxy

Shuffle 掩码“wyxy”。

用于 [shuffle] 和 [shuffleMix]。

### wyxz

Shuffle 掩码“wyxz”。

用于 [shuffle] 和 [shuffleMix]。

### wyyw

Shuffle 掩码“wyyw”。

用于 [shuffle] 和 [shuffleMix]。

### wyyx

Shuffle 掩码“wyyx”。

用于 [shuffle] 和 [shuffleMix]。

### wyyy

Shuffle 掩码“wyyy”。

用于 [shuffle] 和 [shuffleMix]。

### wyyz

Shuffle 掩码“wyyz”。

用于 [shuffle] 和 [shuffleMix]。

### wyzw

Shuffle 掩码“wyzw”。

用于 [shuffle] 和 [shuffleMix]。

### wyzx

Shuffle 掩码“wyzx”。

用于 [shuffle] 和 [shuffleMix]。

### wyzy

Shuffle 掩码“wyzy”。

用于 [shuffle] 和 [shuffleMix]。

### wyzz

Shuffle 掩码“wyzz”。

用于 [shuffle] 和 [shuffleMix]。

### wzww

Shuffle 掩码“wzww”。

用于 [shuffle] 和 [shuffleMix]。

### wzwx

Shuffle 掩码“wzwx”。

用于 [shuffle] 和 [shuffleMix]。

### wzwy

Shuffle 掩码“wzwy”。

用于 [shuffle] 和 [shuffleMix]。

### wzwz

Shuffle 掩码“wzwz”。

用于 [shuffle] 和 [shuffleMix]。

### wzxw

Shuffle 掩码“wzxw”。

用于 [shuffle] 和 [shuffleMix]。

### wzxx

Shuffle 掩码“wzxx”。

用于 [shuffle] 和 [shuffleMix]。

### wzxy

Shuffle 掩码“wzxy”。

用于 [shuffle] 和 [shuffleMix]。

### wzxz

Shuffle 掩码“wzxz”。

用于 [shuffle] 和 [shuffleMix]。

### wzyw

Shuffle 掩码“wzyw”。

用于 [shuffle] 和 [shuffleMix]。

### wzyx

Shuffle 掩码“wzyx”。

用于 [shuffle] 和 [shuffleMix]。

### wzyy

Shuffle 掩码“wzyy”。

用于 [shuffle] 和 [shuffleMix]。

### wzyz

Shuffle 掩码“wzyz”。

用于 [shuffle] 和 [shuffleMix]。

### wzzw

Shuffle 掩码“wzzw”。

用于 [shuffle] 和 [shuffleMix]。

### wzzx

Shuffle 掩码“wzzx”。

用于 [shuffle] 和 [shuffleMix]。

### wzzy

Shuffle 掩码“wzzy”。

用于 [shuffle] 和 [shuffleMix]。

### wzzz

Shuffle 掩码“wzzz”。

用于 [shuffle] 和 [shuffleMix]。

### xwww

Shuffle 掩码“xwww”。

用于 [shuffle] 和 [shuffleMix]。

### xwwx

Shuffle 掩码“xwwx”。

用于 [shuffle] 和 [shuffleMix]。

### xwwy

Shuffle 掩码“xwwy”。

用于 [shuffle] 和 [shuffleMix]。

### xwwz

Shuffle 掩码“xwwz”。

用于 [shuffle] 和 [shuffleMix]。

### xwxw

Shuffle 掩码“xwxw”。

用于 [shuffle] 和 [shuffleMix]。

### xwxx

Shuffle 掩码“xwxx”。

用于 [shuffle] 和 [shuffleMix]。

### xwxy

Shuffle 掩码“xwxy”。

用于 [shuffle] 和 [shuffleMix]。

### xwxz

Shuffle 掩码“xwxz”。

用于 [shuffle] 和 [shuffleMix]。

### xwyw

Shuffle 掩码“xwyw”。

用于 [shuffle] 和 [shuffleMix]。

### xwyx

Shuffle 掩码“xwyx”。

用于 [shuffle] 和 [shuffleMix]。

### xwyy

Shuffle 掩码“xwyy”。

用于 [shuffle] 和 [shuffleMix]。

### xwyz

Shuffle 掩码“xwyz”。

用于 [shuffle] 和 [shuffleMix]。

### xwzw

Shuffle 掩码“xwzw”。

用于 [shuffle] 和 [shuffleMix]。

### xwzx

Shuffle 掩码“xwzx”。

用于 [shuffle] 和 [shuffleMix]。

### xwzy

Shuffle 掩码“xwzy”。

用于 [shuffle] 和 [shuffleMix]。

### xwzz

Shuffle 掩码“xwzz”。

用于 [shuffle] 和 [shuffleMix]。

### xxww

Shuffle 掩码“xxww”。

用于 [shuffle] 和 [shuffleMix]。

### xxwx

Shuffle 掩码“xxwx”。

用于 [shuffle] 和 [shuffleMix]。

### xxwy

Shuffle 掩码“xxwy”。

用于 [shuffle] 和 [shuffleMix]。

### xxwz

Shuffle 掩码“xxwz”。

用于 [shuffle] 和 [shuffleMix]。

### xxxw

Shuffle 掩码“xxxw”。

用于 [shuffle] 和 [shuffleMix]。

### xxxx

Shuffle 掩码“xxxx”。

用于 [shuffle] 和 [shuffleMix]。

### xxxy

Shuffle 掩码“xxxy”。

用于 [shuffle] 和 [shuffleMix]。

### xxxz

Shuffle 掩码“xxxz”。

用于 [shuffle] 和 [shuffleMix]。

### xxyw

Shuffle 掩码“xxyw”。

用于 [shuffle] 和 [shuffleMix]。

### xxyx

Shuffle 掩码“xxyx”。

用于 [shuffle] 和 [shuffleMix]。

### xxyy

Shuffle 掩码“xxyy”。

用于 [shuffle] 和 [shuffleMix]。

### xxyz

Shuffle 掩码“xxyz”。

用于 [shuffle] 和 [shuffleMix]。

### xxzw

Shuffle 掩码“xxzw”。

用于 [shuffle] 和 [shuffleMix]。

### xxzx

Shuffle 掩码“xxzx”。

用于 [shuffle] 和 [shuffleMix]。

### xxzy

Shuffle 掩码“xxzy”。

用于 [shuffle] 和 [shuffleMix]。

### xxzz

Shuffle 掩码“xxzz”。

用于 [shuffle] 和 [shuffleMix]。

### xyww

Shuffle 掩码“xyww”。

用于 [shuffle] 和 [shuffleMix]。

### xywx

Shuffle 掩码“xywx”。

用于 [shuffle] 和 [shuffleMix]。

### xywy

Shuffle 掩码“xywy”。

用于 [shuffle] 和 [shuffleMix]。

### xywz

Shuffle 掩码“xywz”。

用于 [shuffle] 和 [shuffleMix]。

### xyxw

Shuffle 掩码“xyxw”。

用于 [shuffle] 和 [shuffleMix]。

### xyxx

Shuffle 掩码“xyxx”。

用于 [shuffle] 和 [shuffleMix]。

### xyxy

Shuffle 掩码“xyxy”。

用于 [shuffle] 和 [shuffleMix]。

### xyxz

Shuffle 掩码“xyxz”。

用于 [shuffle] 和 [shuffleMix]。

### xyyw

Shuffle 掩码“xyyw”。

用于 [shuffle] 和 [shuffleMix]。

### xyyx

Shuffle 掩码“xyyx”。

用于 [shuffle] 和 [shuffleMix]。

### xyyy

Shuffle 掩码“xyyy”。

用于 [shuffle] 和 [shuffleMix]。

### xyyz

Shuffle 掩码“xyyz”。

用于 [shuffle] 和 [shuffleMix]。

### xyzw

Shuffle 掩码“xyzw”。

用于 [shuffle] 和 [shuffleMix]。

### xyzx

Shuffle 掩码“xyzx”。

用于 [shuffle] 和 [shuffleMix]。

### xyzy

Shuffle 掩码“xyzy”。

用于 [shuffle] 和 [shuffleMix]。

### xyzz

Shuffle 掩码“xyzz”。

用于 [shuffle] 和 [shuffleMix]。

### xzww

Shuffle 掩码“xzww”。

用于 [shuffle] 和 [shuffleMix]。

### xzwx

Shuffle 掩码“xzwx”。

用于 [shuffle] 和 [shuffleMix]。

### xzwy

Shuffle 掩码“xzwy”。

用于 [shuffle] 和 [shuffleMix]。

### xzwz

Shuffle 掩码“xzwz”。

用于 [shuffle] 和 [shuffleMix]。

### xzxw

Shuffle 掩码“xzxw”。

用于 [shuffle] 和 [shuffleMix]。

### xzxx

Shuffle 掩码“xzxx”。

用于 [shuffle] 和 [shuffleMix]。

### xzxy

Shuffle 掩码“xzxy”。

用于 [shuffle] 和 [shuffleMix]。

### xzxz

Shuffle 掩码“xzxz”。

用于 [shuffle] 和 [shuffleMix]。

### xzyw

Shuffle 掩码“xzyw”。

用于 [shuffle] 和 [shuffleMix]。

### xzyx

Shuffle 掩码“xzyx”。

用于 [shuffle] 和 [shuffleMix]。

### xzyy

Shuffle 掩码“xzyy”。

用于 [shuffle] 和 [shuffleMix]。

### xzyz

Shuffle 掩码“xzyz”。

用于 [shuffle] 和 [shuffleMix]。

### xzzw

Shuffle 掩码“xzzw”。

用于 [shuffle] 和 [shuffleMix]。

### xzzx

Shuffle 掩码“xzzx”。

用于 [shuffle] 和 [shuffleMix]。

### xzzy

Shuffle 掩码“xzzy”。

用于 [shuffle] 和 [shuffleMix]。

### xzzz

Shuffle 掩码“xzzz”。

用于 [shuffle] 和 [shuffleMix]。

### ywww

Shuffle 掩码“ywww”。

用于 [shuffle] 和 [shuffleMix]。

### ywwx

Shuffle 掩码“ywwx”。

用于 [shuffle] 和 [shuffleMix]。

### ywwy

Shuffle 掩码“ywwy”。

用于 [shuffle] 和 [shuffleMix]。

### ywwz

Shuffle 掩码“ywwz”。

用于 [shuffle] 和 [shuffleMix]。

### ywxw

Shuffle 掩码“ywxw”。

用于 [shuffle] 和 [shuffleMix]。

### ywxx

Shuffle 掩码“ywxx”。

用于 [shuffle] 和 [shuffleMix]。

### ywxy

Shuffle 掩码“ywxy”。

用于 [shuffle] 和 [shuffleMix]。

### ywxz

Shuffle 掩码“ywxz”。

用于 [shuffle] 和 [shuffleMix]。

### ywyw

Shuffle 掩码“ywyw”。

用于 [shuffle] 和 [shuffleMix]。

### ywyx

Shuffle 掩码“ywyx”。

用于 [shuffle] 和 [shuffleMix]。

### ywyy

Shuffle 掩码“ywyy”。

用于 [shuffle] 和 [shuffleMix]。

### ywyz

Shuffle 掩码“ywyz”。

用于 [shuffle] 和 [shuffleMix]。

### ywzw

Shuffle 掩码“ywzw”。

用于 [shuffle] 和 [shuffleMix]。

### ywzx

Shuffle 掩码“ywzx”。

用于 [shuffle] 和 [shuffleMix]。

### ywzy

Shuffle 掩码“ywzy”。

用于 [shuffle] 和 [shuffleMix]。

### ywzz

Shuffle 掩码“ywzz”。

用于 [shuffle] 和 [shuffleMix]。

### yxww

Shuffle 掩码“yxww”。

用于 [shuffle] 和 [shuffleMix]。

### yxwx

Shuffle 掩码“yxwx”。

用于 [shuffle] 和 [shuffleMix]。

### yxwy

Shuffle 掩码“yxwy”。

用于 [shuffle] 和 [shuffleMix]。

### yxwz

Shuffle 掩码“yxwz”。

用于 [shuffle] 和 [shuffleMix]。

### yxxw

Shuffle 掩码“yxxw”。

用于 [shuffle] 和 [shuffleMix]。

### yxxx

Shuffle 掩码“yxxx”。

用于 [shuffle] 和 [shuffleMix]。

### yxxy

Shuffle 掩码“yxxy”。

用于 [shuffle] 和 [shuffleMix]。

### yxxz

Shuffle 掩码“yxxz”。

用于 [shuffle] 和 [shuffleMix]。

### yxyw

Shuffle 掩码“yxyw”。

用于 [shuffle] 和 [shuffleMix]。

### yxyx

Shuffle 掩码“yxyx”。

用于 [shuffle] 和 [shuffleMix]。

### yxyy

Shuffle 掩码“yxyy”。

用于 [shuffle] 和 [shuffleMix]。

### yxyz

Shuffle 掩码“yxyz”。

用于 [shuffle] 和 [shuffleMix]。

### yxzw

Shuffle 掩码“yxzw”。

用于 [shuffle] 和 [shuffleMix]。

### yxzx

Shuffle 掩码“yxzx”。

用于 [shuffle] 和 [shuffleMix]。

### yxzy

Shuffle 掩码“yxzy”。

用于 [shuffle] 和 [shuffleMix]。

### yxzz

Shuffle 掩码“yxzz”。

用于 [shuffle] 和 [shuffleMix]。

### yyww

Shuffle 掩码“yyww”。

用于 [shuffle] 和 [shuffleMix]。

### yywx

Shuffle 掩码“yywx”。

用于 [shuffle] 和 [shuffleMix]。

### yywy

Shuffle 掩码“yywy”。

用于 [shuffle] 和 [shuffleMix]。

### yywz

Shuffle 掩码“yywz”。

用于 [shuffle] 和 [shuffleMix]。

### yyxw

Shuffle 掩码“yyxw”。

用于 [shuffle] 和 [shuffleMix]。

### yyxx

Shuffle 掩码“yyxx”。

用于 [shuffle] 和 [shuffleMix]。

### yyxy

Shuffle 掩码“yyxy”。

用于 [shuffle] 和 [shuffleMix]。

### yyxz

Shuffle 掩码“yyxz”。

用于 [shuffle] 和 [shuffleMix]。

### yyyw

Shuffle 掩码“yyyw”。

用于 [shuffle] 和 [shuffleMix]。

### yyyx

Shuffle 掩码“yyyx”。

用于 [shuffle] 和 [shuffleMix]。

### yyyy

Shuffle 掩码“yyyy”。

用于 [shuffle] 和 [shuffleMix]。

### yyyz

Shuffle 掩码“yyyz”。

用于 [shuffle] 和 [shuffleMix]。

### yyzw

Shuffle 掩码“yyzw”。

用于 [shuffle] 和 [shuffleMix]。

### yyzx

Shuffle 掩码“yyzx”。

用于 [shuffle] 和 [shuffleMix]。

### yyzy

Shuffle 掩码“yyzy”。

用于 [shuffle] 和 [shuffleMix]。

### yyzz

Shuffle 掩码“yyzz”。

用于 [shuffle] 和 [shuffleMix]。

### yzww

Shuffle 掩码“yzww”。

用于 [shuffle] 和 [shuffleMix]。

### yzwx

Shuffle 掩码“yzwx”。

用于 [shuffle] 和 [shuffleMix]。

### yzwy

Shuffle 掩码“yzwy”。

用于 [shuffle] 和 [shuffleMix]。

### yzwz

Shuffle 掩码“yzwz”。

用于 [shuffle] 和 [shuffleMix]。

### yzxw

Shuffle 掩码“yzxw”。

用于 [shuffle] 和 [shuffleMix]。

### yzxx

Shuffle 掩码“yzxx”。

用于 [shuffle] 和 [shuffleMix]。

### yzxy

Shuffle 掩码“yzxy”。

用于 [shuffle] 和 [shuffleMix]。

### yzxz

Shuffle 掩码“yzxz”。

用于 [shuffle] 和 [shuffleMix]。

### yzyw

Shuffle 掩码“yzyw”。

用于 [shuffle] 和 [shuffleMix]。

### yzyx

Shuffle 掩码“yzyx”。

用于 [shuffle] 和 [shuffleMix]。

### yzyy

Shuffle 掩码“yzyy”。

用于 [shuffle] 和 [shuffleMix]。

### yzyz

Shuffle 掩码“yzyz”。

用于 [shuffle] 和 [shuffleMix]。

### yzzw

Shuffle 掩码“yzzw”。

用于 [shuffle] 和 [shuffleMix]。

### yzzx

Shuffle 掩码“yzzx”。

用于 [shuffle] 和 [shuffleMix]。

### yzzy

Shuffle 掩码“yzzy”。

用于 [shuffle] 和 [shuffleMix]。

### yzzz

Shuffle 掩码“yzzz”。

用于 [shuffle] 和 [shuffleMix]。

### zwww

Shuffle 掩码“zwww”。

用于 [shuffle] 和 [shuffleMix]。

### zwwx

Shuffle 掩码“zwwx”。

用于 [shuffle] 和 [shuffleMix]。

### zwwy

Shuffle 掩码“zwwy”。

用于 [shuffle] 和 [shuffleMix]。

### zwwz

Shuffle 掩码“zwwz”。

用于 [shuffle] 和 [shuffleMix]。

### zwxw

Shuffle 掩码“zwxw”。

用于 [shuffle] 和 [shuffleMix]。

### zwxx

Shuffle 掩码“zwxx”。

用于 [shuffle] 和 [shuffleMix]。

### zwxy

Shuffle 掩码“zwxy”。

用于 [shuffle] 和 [shuffleMix]。

### zwxz

Shuffle 掩码“zwxz”。

用于 [shuffle] 和 [shuffleMix]。

### zwyw

Shuffle 掩码“zwyw”。

用于 [shuffle] 和 [shuffleMix]。

### zwyx

Shuffle 掩码“zwyx”。

用于 [shuffle] 和 [shuffleMix]。

### zwyy

Shuffle 掩码“zwyy”。

用于 [shuffle] 和 [shuffleMix]。

### zwyz

Shuffle 掩码“zwyz”。

用于 [shuffle] 和 [shuffleMix]。

### zwzw

Shuffle 掩码“zwzw”。

用于 [shuffle] 和 [shuffleMix]。

### zwzx

Shuffle 掩码“zwzx”。

用于 [shuffle] 和 [shuffleMix]。

### zwzy

Shuffle 掩码“zwzy”。

用于 [shuffle] 和 [shuffleMix]。

### zwzz

Shuffle 掩码“zwzz”。

用于 [shuffle] 和 [shuffleMix]。

### zxww

Shuffle 掩码“zxww”。

用于 [shuffle] 和 [shuffleMix]。

### zxwx

Shuffle 掩码“zxwx”。

用于 [shuffle] 和 [shuffleMix]。

### zxwy

Shuffle 掩码“zxwy”。

用于 [shuffle] 和 [shuffleMix]。

### zxwz

Shuffle 掩码“zxwz”。

用于 [shuffle] 和 [shuffleMix]。

### zxxw

Shuffle 掩码“zxxw”。

用于 [shuffle] 和 [shuffleMix]。

### zxxx

Shuffle 掩码“zxxx”。

用于 [shuffle] 和 [shuffleMix]。

### zxxy

Shuffle 掩码“zxxy”。

用于 [shuffle] 和 [shuffleMix]。

### zxxz

Shuffle 掩码“zxxz”。

用于 [shuffle] 和 [shuffleMix]。

### zxyw

Shuffle 掩码“zxyw”。

用于 [shuffle] 和 [shuffleMix]。

### zxyx

Shuffle 掩码“zxyx”。

用于 [shuffle] 和 [shuffleMix]。

### zxyy

Shuffle 掩码“zxyy”。

用于 [shuffle] 和 [shuffleMix]。

### zxyz

Shuffle 掩码“zxyz”。

用于 [shuffle] 和 [shuffleMix]。

### zxzw

Shuffle 掩码“zxzw”。

用于 [shuffle] 和 [shuffleMix]。

### zxzx

Shuffle 掩码“zxzx”。

用于 [shuffle] 和 [shuffleMix]。

### zxzy

Shuffle 掩码“zxzy”。

用于 [shuffle] 和 [shuffleMix]。

### zxzz

Shuffle 掩码“zxzz”。

用于 [shuffle] 和 [shuffleMix]。

### zyww

Shuffle 掩码“zyww”。

用于 [shuffle] 和 [shuffleMix]。

### zywx

Shuffle 掩码“zywx”。

用于 [shuffle] 和 [shuffleMix]。

### zywy

Shuffle 掩码“zywy”。

用于 [shuffle] 和 [shuffleMix]。

### zywz

Shuffle 掩码“zywz”。

用于 [shuffle] 和 [shuffleMix]。

### zyxw

Shuffle 掩码“zyxw”。

用于 [shuffle] 和 [shuffleMix]。

### zyxx

Shuffle 掩码“zyxx”。

用于 [shuffle] 和 [shuffleMix]。

### zyxy

Shuffle 掩码“zyxy”。

用于 [shuffle] 和 [shuffleMix]。

### zyxz

Shuffle 掩码“zyxz”。

用于 [shuffle] 和 [shuffleMix]。

### zyyw

Shuffle 掩码“zyyw”。

用于 [shuffle] 和 [shuffleMix]。

### zyyx

Shuffle 掩码“zyyx”。

用于 [shuffle] 和 [shuffleMix]。

### zyyy

Shuffle 掩码“zyyy”。

用于 [shuffle] 和 [shuffleMix]。

### zyyz

Shuffle 掩码“zyyz”。

用于 [shuffle] 和 [shuffleMix]。

### zyzw

Shuffle 掩码“zyzw”。

用于 [shuffle] 和 [shuffleMix]。

### zyzx

Shuffle 掩码“zyzx”。

用于 [shuffle] 和 [shuffleMix]。

### zyzy

Shuffle 掩码“zyzy”。

用于 [shuffle] 和 [shuffleMix]。

### zyzz

Shuffle 掩码“zyzz”。

用于 [shuffle] 和 [shuffleMix]。

### zzww

Shuffle 掩码“zzww”。

用于 [shuffle] 和 [shuffleMix]。

### zzwx

Shuffle 掩码“zzwx”。

用于 [shuffle] 和 [shuffleMix]。

### zzwy

Shuffle 掩码“zzwy”。

用于 [shuffle] 和 [shuffleMix]。

### zzwz

Shuffle 掩码“zzwz”。

用于 [shuffle] 和 [shuffleMix]。

### zzxw

Shuffle 掩码“zzxw”。

用于 [shuffle] 和 [shuffleMix]。

### zzxx

Shuffle 掩码“zzxx”。

用于 [shuffle] 和 [shuffleMix]。

### zzxy

Shuffle 掩码“zzxy”。

用于 [shuffle] 和 [shuffleMix]。

### zzxz

Shuffle 掩码“zzxz”。

用于 [shuffle] 和 [shuffleMix]。

### zzyw

Shuffle 掩码“zzyw”。

用于 [shuffle] 和 [shuffleMix]。

### zzyx

Shuffle 掩码“zzyx”。

用于 [shuffle] 和 [shuffleMix]。

### zzyy

Shuffle 掩码“zzyy”。

用于 [shuffle] 和 [shuffleMix]。

### zzyz

Shuffle 掩码“zzyz”。

用于 [shuffle] 和 [shuffleMix]。

### zzzw

Shuffle 掩码“zzzw”。

用于 [shuffle] 和 [shuffleMix]。

### zzzx

Shuffle 掩码“zzzx”。

用于 [shuffle] 和 [shuffleMix]。

### zzzy

Shuffle 掩码“zzzy”。

用于 [shuffle] 和 [shuffleMix]。

### zzzz

Shuffle 掩码“zzzz”。

用于 [shuffle] 和 [shuffleMix]。

## 实例属性

### signMask

无 setter
每个通道的符号位（以单个位表示）。

每个通道的 32 位浮点值的符号位存储在此值的低 4 位中：

- [x] 通道对应第 0 位。
- [y] 通道对应第 1 位。
- [z] 通道对应第 2 位。
- [w] 通道对应第 3 位。

### w

无 setter
“w” 通道的值。

### x

无 setter
“x” 通道的值。

### y

无 setter
“y” 通道的值。

### z

无 setter
“z” 通道的值。

## 实例方法

### abs

```dart
Float32x4 abs()
```

按通道转换为绝对值。

将每个通道的值转换为非负值：如果该值为负，则取其相反数；如果该值非负，则保持原值。

返回每个通道的运算结果。

### clamp

```dart
Float32x4 clamp(Float32x4 lowerLimit, Float32x4 upperLimit)
```

按通道钳制到一个范围内。

将每个通道的值钳制到最小值（[lowerLimit] 对应通道的值）与最大值（[upperLimit] 对应通道的值）之间。如果原始值小于最小值，则结果为最小值；如果原始值大于最大值，则结果为最大值。如果最大值小于最小值，或者这三个值中有任意一个是 NaN 值，则结果未作规定，但结果仍会是这三个值之一，若涉及 NaN 值，结果也可能是另一个不同的 NaN 值。

返回每个通道的运算结果。

### equal

```dart
Int32x4 equal(Float32x4 other)
```

按通道进行相等比较。

使用 32 位浮点数比较方式，将此值每个通道的 32 位浮点值与 [other] 对应通道的值进行比较。_对于浮点数比较，与 NaN 值的比较结果始终为 false，并且 -0.0（负零）被视为等于 0.0（正零），而不是严格小于它。_ 每个通道的结果是一个 32 位有符号整数：如果此对象的值与 [other] 的值 _相等_，结果为 -1（所有位均置 1）；否则（包括任一值为 NaN 值的情况）结果为 0（所有位均清零）。

返回四个值，且这四个值始终为 0 或 -1。

### greaterThan

```dart
Int32x4 greaterThan(Float32x4 other)
```

按通道进行大于比较。

使用 32 位浮点数比较方式，将此值每个通道的 32 位浮点值与 [other] 对应通道的值进行比较。_对于浮点数比较，与 NaN 值的比较结果始终为 false，并且 -0.0（负零）被视为等于 0.0（正零），而不是严格小于它。_ 每个通道的结果是一个 32 位有符号整数：如果此对象的值 _大于_ [other] 的值，结果为 -1（所有位均置 1）；否则（包括任一值为 NaN 值的情况）结果为 0（所有位均清零）。

返回四个值，且这四个值始终为 0 或 -1。

### greaterThanOrEqual

```dart
Int32x4 greaterThanOrEqual(Float32x4 other)
```

按通道进行大于等于比较。

使用 32 位浮点数比较方式，将此值每个通道的 32 位浮点值与 [other] 对应通道的值进行比较。_对于浮点数比较，与 NaN 值的比较结果始终为 false，并且 -0.0（负零）被视为等于 0.0（正零），而不是严格小于它。_ 每个通道的结果是一个 32 位有符号整数：如果此对象的值 _大于或等于_ [other] 的值，结果为 -1（所有位均置 1）；否则（包括任一值为 NaN 值的情况）结果为 0（所有位均清零）。

返回四个值，且这四个值始终为 0 或 -1。

### lessThan

```dart
Int32x4 lessThan(Float32x4 other)
```

按通道进行小于比较。

使用 32 位浮点数比较方式，将此值每个通道的 32 位浮点值与 [other] 对应通道的值进行比较。_对于浮点数比较，与 NaN 值的比较结果始终为 false，并且 -0.0（负零）被视为等于 0.0（正零），而不是严格小于它。_ 每个通道的结果是一个 32 位有符号整数：如果此对象的值 _小于_ [other] 的值，结果为 -1（所有位均置 1）；否则（包括任一值为 NaN 值的情况）结果为 0（所有位均清零）。

返回四个值，且这四个值始终为 0 或 -1。

### lessThanOrEqual

```dart
Int32x4 lessThanOrEqual(Float32x4 other)
```

按通道进行小于等于比较。

使用 32 位浮点数比较方式，将此值每个通道的 32 位浮点值与 [other] 对应通道的值进行比较。_对于浮点数比较，与 NaN 值的比较结果始终为 false，并且 -0.0（负零）被视为等于 0.0（正零），而不是严格小于它。_ 每个通道的结果是一个 32 位有符号整数：如果此对象的值 _小于或等于_ [other] 的值，结果为 -1（所有位均置 1）；否则（包括任一值为 NaN 值的情况）结果为 0（所有位均清零）。

返回四个值，且这四个值始终为 0 或 -1。

### max

```dart
Float32x4 max(Float32x4 other)
```

按通道取最大值。

对每个通道，选取此值与 [other] 中较大的那个通道值。

如果两个通道值中有一个更大，则结果为较大的那个值。如果任一通道包含 NaN 值，或者两个值分别为 -0.0 和 0.0（此时两者互不大于也不小于对方），则结果未作规定。不同平台在这些情况下可能给出不同的结果，但结果始终是其中一个通道值。

返回每个通道的运算结果。

### min

```dart
Float32x4 min(Float32x4 other)
```

按通道取最小值。

对每个通道，选取此值与 [other] 中较小的那个通道值。

如果两个通道值中有一个更小，则结果为较小的那个值。如果任一通道包含 NaN 值，或者两个值分别为 -0.0 和 0.0（此时两者互不大于也不小于对方），则结果未作规定。不同平台在这些情况下可能给出不同的结果，但结果始终是其中一个通道值。

返回每个通道的运算结果。

### notEqual

```dart
Int32x4 notEqual(Float32x4 other)
```

按通道进行不等比较。

使用 32 位浮点数比较方式，将此值每个通道的 32 位浮点值与 [other] 对应通道的值进行比较。_对于浮点数比较，与 NaN 值的比较结果始终为 false，并且 -0.0（负零）被视为等于 0.0（正零），而不是严格小于它。_ 每个通道的结果是一个 32 位有符号整数：如果此对象的值与 [other] 的值 _不相等_，结果为 -1（所有位均置 1）；否则（包括任一值为 NaN 值的情况）结果为 0（所有位均清零）。

返回四个值，且这四个值始终为 0 或 -1。

### reciprocal

```dart
Float32x4 reciprocal()
```

按通道取倒数。

对每个通道，计算用 1.0 除以该通道值的结果。

如果该值是 NaN 值，则结果也是 NaN 值。如果该值为无穷大，则结果为符号相同的零值。如果该值为零，则结果为符号相同的无穷大。否则，结果是用 1 除以该通道（有限且非零）的值所得数学结果的近似值。

返回每个通道的运算结果。

### reciprocalSqrt

```dart
Float32x4 reciprocalSqrt()
```

按通道计算平方根倒数的近似值。

其结果近似于先执行 [reciprocal] 再执行 [sqrt]，或先执行 [sqrt] 再执行 [reciprocal] 所得到的结果，但由于是直接计算结果、不产生中间结果，并且可能整体以较低精度运算，因此可能更精确和/或更高效。

由于近似和精度上的差异，不同平台的结果可能有所不同，对于 [sqrt] 与 [reciprocal] 顺序会产生影响的值也是如此。后一种情况具体适用于 `-0.0`：`sqrt(-0.0)` 被定义为 -0.0，对其取 `reciprocal` 得到 -Infinity；而按相反顺序计算，则会先对 -Infinity 求 `sqrt`，结果为 NaN。

### scale

```dart
Float32x4 scale(double scale)
```

按通道乘以 [scale]。

返回一个结果，其中每个通道都是此值对应通道与 [scale] 相乘的结果。这一计算既可以通过将通道值转换为 64 位浮点数、与 [scale] 相乘后再转换回 32 位浮点数完成，也可以通过将 [scale] 转换为 32 位浮点数并执行 32 位浮点数乘法完成。

在后一种情况下，等价于 `thisValue * Float32x4.splat(s)`。

### shuffle

```dart
Float32x4 shuffle(int mask)
```

根据 [mask] 重新排列各通道的值。

[mask] 必须是从 [xxxx] 到 [wwww] 之间 256 个重排掩码之一。

创建一个新的 [Float32x4]，其各通道的值根据重排掩码的各个字母从此值的对应通道中取得：结果的 [x] 通道取自重排掩码名称中第一个字母对应的通道，[y] 通道取自第二个字母，[z] 通道取自第三个字母，[w] 通道取自第四个字母。

例如，重排掩码 [wxyz] 创建的新 `Float32x4` 的 [x] 通道是此值的 [w] 通道，因为重排掩码名称 `wxyz` 的第一个字母是 “w”；结果的 `y`、`z`、`w` 通道则依次是此值的 `x`、`y`、`z` 通道的值。

[xyzw] 这个“恒等重排”掩码得到的结果与原值的各通道相同。

有些掩码会保留所有通道的值，只是重新排列顺序；另一些掩码则会复制部分通道的值，同时丢弃其他通道的值。

例如，执行 `v1.shuffle(yyyy)` 等价于 `Float32x4.splat(v1.y)`。

### shuffleMix

```dart
Float32x4 shuffleMix(Float32x4 other, int mask)
```

使用 [mask] 从两个 [Float32x4] 值中选取通道进行混合。

创建一个新的 [Float32x4]：其 [x] 和 [y] 通道从此值中选取，选取依据是 [mask] 名称的前两个字母；其 [z] 和 [w] 通道从 [other] 中选取，选取依据是 `mask` 名称的后两个字母。

例如，`v1.shuffleMix(v2, Float32x4.xyzw)` 等价于 `Float32x4(v1.x, v1.y, v2.z, v2.w)`。

如果 [other] 与此 `Float32x4` 是同一个值，则此函数等同于 [shuffle]。也就是说，执行 `v1.shuffleMix(v1, mask)` 等价于 `v1.shuffle(mask)`。

### sqrt

```dart
Float32x4 sqrt()
```

按通道计算平方根。

对每个通道，计算该通道值的 32 位浮点平方根。

如果原始值小于零或本身就是 NaN 值，则该通道的结果为 NaN 值。如果原始值为负零 -0.0，结果仍为该值本身。如果原始值为正无穷大，结果为正无穷大。否则，结果为原始值数学平方根的近似正值。

返回每个通道的运算结果。

### withW

```dart
Float32x4 withW(double w)
```

此值的一个副本，但 [Float32x4.w] 通道的值被设置为 [w]。

返回一个新的 [Float32x4]，其 [x]、[y]、[z] 通道的值与此值相同，[Float32x4.w] 通道的值为 [w] 转换成的 32 位浮点数。

### withX

```dart
Float32x4 withX(double x)
```

此值的一个副本，但 [Float32x4.x] 通道的值被设置为 [x]。

返回一个新的 [Float32x4]，其 [y]、[z]、[w] 通道的值与此值相同，[Float32x4.x] 通道的值为 [x] 转换成的 32 位浮点数。

### withY

```dart
Float32x4 withY(double y)
```

此值的一个副本，但 [Float32x4.y] 通道的值被设置为 [y]。

返回一个新的 [Float32x4]，其 [x]、[z]、[w] 通道的值与此值相同，[Float32x4.y] 通道的值为 [y] 转换成的 32 位浮点数。

### withZ

```dart
Float32x4 withZ(double z)
```

此值的一个副本，但 [Float32x4.z] 通道的值被设置为 [z]。

返回一个新的 [Float32x4]，其 [x]、[y]、[w] 通道的值与此值相同，[Float32x4.z] 通道的值为 [z] 转换成的 32 位浮点数。

## 操作符

### *

```dart
Float32x4 operator *(Float32x4 other)
```

按通道相乘。

将此值每个通道的值与 [other] 对应通道的值相乘。

返回每个通道的运算结果。

### +

```dart
Float32x4 operator +(Float32x4 other)
```

按通道相加。

将此值每个通道的值与 [other] 对应通道的值相加。

返回每个通道的运算结果。

### -

```dart
Float32x4 operator -()
```

按通道取负。

返回一个结果，其中每个通道都是此值对应通道的相反数。

### -

```dart
Float32x4 operator -(Float32x4 other)
```

按通道相减。

用此值每个通道的值减去 [other] 对应通道的值。

返回每个通道的运算结果。

### /

```dart
Float32x4 operator /(Float32x4 other)
```

按通道相除。

用此值每个通道的值除以 [other] 对应通道的值。

返回每个通道的运算结果。
