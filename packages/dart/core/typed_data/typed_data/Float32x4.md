---
title: Float32x4
slug: Float32x4-class
---

Four 32-bit floating point values.

Float32x4 stores four 32-bit floating point values in "lanes". The lanes are named [x], [y], [z], and [w] respectively.

Single operations can be performed on the multiple values of one or more `Float32x4`s, which will perform the corresponding operation for each lane of the operands, and provide a new `Float32x4` (or similar multi-value) result with the results from each lane.

The `Float32x4` class cannot be extended or implemented.

## 构造函数

### new

```dart
Float32x4(double x, double y, double z, double w)
```

Creates a `Float32x4` containing the 32-bit float values of the arguments.

The created value has [Float32x4.x], [Float32x4.y], [Float32x4.z] and [Float32x4.w] values that are the 32-bit floating point values created from the [x], [y], [z] and [w] arguments by conversion from 64-bit floating point to 32-bit floating point values.

The conversion from 64-bit float to 32-bit float loses significant precision, and may become zero or infinite even if the original 64-bit floating point value was non-zero and finite.

### fromFloat64x2

```dart
Float32x4.fromFloat64x2(Float64x2 xy)
```

Creates a `Float32x4` with its [x] and [y] lanes set to values from [xy].

The created value has [Float32x4.x] and [Float32x4.y] values which are the conversions of the [Float64x2.x] and [Float64x2.y] lanes of [xy] to 32-bit floating point values. The [Float32x4.z] and [Float32x4.w] lanes are set to the zero value.

### fromInt32x4Bits

```dart
Float32x4.fromInt32x4Bits(Int32x4 bits)
```

Creates a `Float32x4` with 32-bit float values from the provided bits.

The created value has [Float32x4.x], [Float32x4.y], [Float32x4.z] and [Float32x4.w] values, which are the 32-bit floating point values of the bit-representations of the corresponding lanes of [bits].

The conversion is performed using the _platform endianness_ for both 32-bit integers and 32-bit floating point numbers.

### splat

```dart
Float32x4.splat(double value)
```

Creates a `Float32x4` with the same 32-bit float value four times.

The created value has the same [Float32x4.x], [Float32x4.y], [Float32x4.z] and [Float32x4.w] value, which is the 32-bit floating point value created by converting the 64-bit floating point [value] to a 32-bit floating point value.

The conversion from 64-bit float to 32-bit float loses significant precision, and may become zero or infinite even if the original 64-bit floating point value was non-zero and finite.

### zero

```dart
Float32x4.zero()
```

Creates a `Float32x4` with all values being zero.

The created value has the same [Float32x4.x], [Float32x4.y], [Float32x4.z] and [Float32x4.w] value, which is the 32-bit floating point zero value.

## 静态属性

### wwww

Shuffle mask "wwww".

Used by [shuffle] and [shuffleMix].

### wwwx

Shuffle mask "wwwx".

Used by [shuffle] and [shuffleMix].

### wwwy

Shuffle mask "wwwy".

Used by [shuffle] and [shuffleMix].

### wwwz

Shuffle mask "wwwz".

Used by [shuffle] and [shuffleMix].

### wwxw

Shuffle mask "wwxw".

Used by [shuffle] and [shuffleMix].

### wwxx

Shuffle mask "wwxx".

Used by [shuffle] and [shuffleMix].

### wwxy

Shuffle mask "wwxy".

Used by [shuffle] and [shuffleMix].

### wwxz

Shuffle mask "wwxz".

Used by [shuffle] and [shuffleMix].

### wwyw

Shuffle mask "wwyw".

Used by [shuffle] and [shuffleMix].

### wwyx

Shuffle mask "wwyx".

Used by [shuffle] and [shuffleMix].

### wwyy

Shuffle mask "wwyy".

Used by [shuffle] and [shuffleMix].

### wwyz

Shuffle mask "wwyz".

Used by [shuffle] and [shuffleMix].

### wwzw

Shuffle mask "wwzw".

Used by [shuffle] and [shuffleMix].

### wwzx

Shuffle mask "wwzx".

Used by [shuffle] and [shuffleMix].

### wwzy

Shuffle mask "wwzy".

Used by [shuffle] and [shuffleMix].

### wwzz

Shuffle mask "wwzz".

Used by [shuffle] and [shuffleMix].

### wxww

Shuffle mask "wxww".

Used by [shuffle] and [shuffleMix].

### wxwx

Shuffle mask "wxwx".

Used by [shuffle] and [shuffleMix].

### wxwy

Shuffle mask "wxwy".

Used by [shuffle] and [shuffleMix].

### wxwz

Shuffle mask "wxwz".

Used by [shuffle] and [shuffleMix].

### wxxw

Shuffle mask "wxxw".

Used by [shuffle] and [shuffleMix].

### wxxx

Shuffle mask "wxxx".

Used by [shuffle] and [shuffleMix].

### wxxy

Shuffle mask "wxxy".

Used by [shuffle] and [shuffleMix].

### wxxz

Shuffle mask "wxxz".

Used by [shuffle] and [shuffleMix].

### wxyw

Shuffle mask "wxyw".

Used by [shuffle] and [shuffleMix].

### wxyx

Shuffle mask "wxyx".

Used by [shuffle] and [shuffleMix].

### wxyy

Shuffle mask "wxyy".

Used by [shuffle] and [shuffleMix].

### wxyz

Shuffle mask "wxyz".

Used by [shuffle] and [shuffleMix].

### wxzw

Shuffle mask "wxzw".

Used by [shuffle] and [shuffleMix].

### wxzx

Shuffle mask "wxzx".

Used by [shuffle] and [shuffleMix].

### wxzy

Shuffle mask "wxzy".

Used by [shuffle] and [shuffleMix].

### wxzz

Shuffle mask "wxzz".

Used by [shuffle] and [shuffleMix].

### wyww

Shuffle mask "wyww".

Used by [shuffle] and [shuffleMix].

### wywx

Shuffle mask "wywx".

Used by [shuffle] and [shuffleMix].

### wywy

Shuffle mask "wywy".

Used by [shuffle] and [shuffleMix].

### wywz

Shuffle mask "wywz".

Used by [shuffle] and [shuffleMix].

### wyxw

Shuffle mask "wyxw".

Used by [shuffle] and [shuffleMix].

### wyxx

Shuffle mask "wyxx".

Used by [shuffle] and [shuffleMix].

### wyxy

Shuffle mask "wyxy".

Used by [shuffle] and [shuffleMix].

### wyxz

Shuffle mask "wyxz".

Used by [shuffle] and [shuffleMix].

### wyyw

Shuffle mask "wyyw".

Used by [shuffle] and [shuffleMix].

### wyyx

Shuffle mask "wyyx".

Used by [shuffle] and [shuffleMix].

### wyyy

Shuffle mask "wyyy".

Used by [shuffle] and [shuffleMix].

### wyyz

Shuffle mask "wyyz".

Used by [shuffle] and [shuffleMix].

### wyzw

Shuffle mask "wyzw".

Used by [shuffle] and [shuffleMix].

### wyzx

Shuffle mask "wyzx".

Used by [shuffle] and [shuffleMix].

### wyzy

Shuffle mask "wyzy".

Used by [shuffle] and [shuffleMix].

### wyzz

Shuffle mask "wyzz".

Used by [shuffle] and [shuffleMix].

### wzww

Shuffle mask "wzww".

Used by [shuffle] and [shuffleMix].

### wzwx

Shuffle mask "wzwx".

Used by [shuffle] and [shuffleMix].

### wzwy

Shuffle mask "wzwy".

Used by [shuffle] and [shuffleMix].

### wzwz

Shuffle mask "wzwz".

Used by [shuffle] and [shuffleMix].

### wzxw

Shuffle mask "wzxw".

Used by [shuffle] and [shuffleMix].

### wzxx

Shuffle mask "wzxx".

Used by [shuffle] and [shuffleMix].

### wzxy

Shuffle mask "wzxy".

Used by [shuffle] and [shuffleMix].

### wzxz

Shuffle mask "wzxz".

Used by [shuffle] and [shuffleMix].

### wzyw

Shuffle mask "wzyw".

Used by [shuffle] and [shuffleMix].

### wzyx

Shuffle mask "wzyx".

Used by [shuffle] and [shuffleMix].

### wzyy

Shuffle mask "wzyy".

Used by [shuffle] and [shuffleMix].

### wzyz

Shuffle mask "wzyz".

Used by [shuffle] and [shuffleMix].

### wzzw

Shuffle mask "wzzw".

Used by [shuffle] and [shuffleMix].

### wzzx

Shuffle mask "wzzx".

Used by [shuffle] and [shuffleMix].

### wzzy

Shuffle mask "wzzy".

Used by [shuffle] and [shuffleMix].

### wzzz

Shuffle mask "wzzz".

Used by [shuffle] and [shuffleMix].

### xwww

Shuffle mask "xwww".

Used by [shuffle] and [shuffleMix].

### xwwx

Shuffle mask "xwwx".

Used by [shuffle] and [shuffleMix].

### xwwy

Shuffle mask "xwwy".

Used by [shuffle] and [shuffleMix].

### xwwz

Shuffle mask "xwwz".

Used by [shuffle] and [shuffleMix].

### xwxw

Shuffle mask "xwxw".

Used by [shuffle] and [shuffleMix].

### xwxx

Shuffle mask "xwxx".

Used by [shuffle] and [shuffleMix].

### xwxy

Shuffle mask "xwxy".

Used by [shuffle] and [shuffleMix].

### xwxz

Shuffle mask "xwxz".

Used by [shuffle] and [shuffleMix].

### xwyw

Shuffle mask "xwyw".

Used by [shuffle] and [shuffleMix].

### xwyx

Shuffle mask "xwyx".

Used by [shuffle] and [shuffleMix].

### xwyy

Shuffle mask "xwyy".

Used by [shuffle] and [shuffleMix].

### xwyz

Shuffle mask "xwyz".

Used by [shuffle] and [shuffleMix].

### xwzw

Shuffle mask "xwzw".

Used by [shuffle] and [shuffleMix].

### xwzx

Shuffle mask "xwzx".

Used by [shuffle] and [shuffleMix].

### xwzy

Shuffle mask "xwzy".

Used by [shuffle] and [shuffleMix].

### xwzz

Shuffle mask "xwzz".

Used by [shuffle] and [shuffleMix].

### xxww

Shuffle mask "xxww".

Used by [shuffle] and [shuffleMix].

### xxwx

Shuffle mask "xxwx".

Used by [shuffle] and [shuffleMix].

### xxwy

Shuffle mask "xxwy".

Used by [shuffle] and [shuffleMix].

### xxwz

Shuffle mask "xxwz".

Used by [shuffle] and [shuffleMix].

### xxxw

Shuffle mask "xxxw".

Used by [shuffle] and [shuffleMix].

### xxxx

Shuffle mask "xxxx".

Used by [shuffle] and [shuffleMix].

### xxxy

Shuffle mask "xxxy".

Used by [shuffle] and [shuffleMix].

### xxxz

Shuffle mask "xxxz".

Used by [shuffle] and [shuffleMix].

### xxyw

Shuffle mask "xxyw".

Used by [shuffle] and [shuffleMix].

### xxyx

Shuffle mask "xxyx".

Used by [shuffle] and [shuffleMix].

### xxyy

Shuffle mask "xxyy".

Used by [shuffle] and [shuffleMix].

### xxyz

Shuffle mask "xxyz".

Used by [shuffle] and [shuffleMix].

### xxzw

Shuffle mask "xxzw".

Used by [shuffle] and [shuffleMix].

### xxzx

Shuffle mask "xxzx".

Used by [shuffle] and [shuffleMix].

### xxzy

Shuffle mask "xxzy".

Used by [shuffle] and [shuffleMix].

### xxzz

Shuffle mask "xxzz".

Used by [shuffle] and [shuffleMix].

### xyww

Shuffle mask "xyww".

Used by [shuffle] and [shuffleMix].

### xywx

Shuffle mask "xywx".

Used by [shuffle] and [shuffleMix].

### xywy

Shuffle mask "xywy".

Used by [shuffle] and [shuffleMix].

### xywz

Shuffle mask "xywz".

Used by [shuffle] and [shuffleMix].

### xyxw

Shuffle mask "xyxw".

Used by [shuffle] and [shuffleMix].

### xyxx

Shuffle mask "xyxx".

Used by [shuffle] and [shuffleMix].

### xyxy

Shuffle mask "xyxy".

Used by [shuffle] and [shuffleMix].

### xyxz

Shuffle mask "xyxz".

Used by [shuffle] and [shuffleMix].

### xyyw

Shuffle mask "xyyw".

Used by [shuffle] and [shuffleMix].

### xyyx

Shuffle mask "xyyx".

Used by [shuffle] and [shuffleMix].

### xyyy

Shuffle mask "xyyy".

Used by [shuffle] and [shuffleMix].

### xyyz

Shuffle mask "xyyz".

Used by [shuffle] and [shuffleMix].

### xyzw

Shuffle mask "xyzw".

Used by [shuffle] and [shuffleMix].

### xyzx

Shuffle mask "xyzx".

Used by [shuffle] and [shuffleMix].

### xyzy

Shuffle mask "xyzy".

Used by [shuffle] and [shuffleMix].

### xyzz

Shuffle mask "xyzz".

Used by [shuffle] and [shuffleMix].

### xzww

Shuffle mask "xzww".

Used by [shuffle] and [shuffleMix].

### xzwx

Shuffle mask "xzwx".

Used by [shuffle] and [shuffleMix].

### xzwy

Shuffle mask "xzwy".

Used by [shuffle] and [shuffleMix].

### xzwz

Shuffle mask "xzwz".

Used by [shuffle] and [shuffleMix].

### xzxw

Shuffle mask "xzxw".

Used by [shuffle] and [shuffleMix].

### xzxx

Shuffle mask "xzxx".

Used by [shuffle] and [shuffleMix].

### xzxy

Shuffle mask "xzxy".

Used by [shuffle] and [shuffleMix].

### xzxz

Shuffle mask "xzxz".

Used by [shuffle] and [shuffleMix].

### xzyw

Shuffle mask "xzyw".

Used by [shuffle] and [shuffleMix].

### xzyx

Shuffle mask "xzyx".

Used by [shuffle] and [shuffleMix].

### xzyy

Shuffle mask "xzyy".

Used by [shuffle] and [shuffleMix].

### xzyz

Shuffle mask "xzyz".

Used by [shuffle] and [shuffleMix].

### xzzw

Shuffle mask "xzzw".

Used by [shuffle] and [shuffleMix].

### xzzx

Shuffle mask "xzzx".

Used by [shuffle] and [shuffleMix].

### xzzy

Shuffle mask "xzzy".

Used by [shuffle] and [shuffleMix].

### xzzz

Shuffle mask "xzzz".

Used by [shuffle] and [shuffleMix].

### ywww

Shuffle mask "ywww".

Used by [shuffle] and [shuffleMix].

### ywwx

Shuffle mask "ywwx".

Used by [shuffle] and [shuffleMix].

### ywwy

Shuffle mask "ywwy".

Used by [shuffle] and [shuffleMix].

### ywwz

Shuffle mask "ywwz".

Used by [shuffle] and [shuffleMix].

### ywxw

Shuffle mask "ywxw".

Used by [shuffle] and [shuffleMix].

### ywxx

Shuffle mask "ywxx".

Used by [shuffle] and [shuffleMix].

### ywxy

Shuffle mask "ywxy".

Used by [shuffle] and [shuffleMix].

### ywxz

Shuffle mask "ywxz".

Used by [shuffle] and [shuffleMix].

### ywyw

Shuffle mask "ywyw".

Used by [shuffle] and [shuffleMix].

### ywyx

Shuffle mask "ywyx".

Used by [shuffle] and [shuffleMix].

### ywyy

Shuffle mask "ywyy".

Used by [shuffle] and [shuffleMix].

### ywyz

Shuffle mask "ywyz".

Used by [shuffle] and [shuffleMix].

### ywzw

Shuffle mask "ywzw".

Used by [shuffle] and [shuffleMix].

### ywzx

Shuffle mask "ywzx".

Used by [shuffle] and [shuffleMix].

### ywzy

Shuffle mask "ywzy".

Used by [shuffle] and [shuffleMix].

### ywzz

Shuffle mask "ywzz".

Used by [shuffle] and [shuffleMix].

### yxww

Shuffle mask "yxww".

Used by [shuffle] and [shuffleMix].

### yxwx

Shuffle mask "yxwx".

Used by [shuffle] and [shuffleMix].

### yxwy

Shuffle mask "yxwy".

Used by [shuffle] and [shuffleMix].

### yxwz

Shuffle mask "yxwz".

Used by [shuffle] and [shuffleMix].

### yxxw

Shuffle mask "yxxw".

Used by [shuffle] and [shuffleMix].

### yxxx

Shuffle mask "yxxx".

Used by [shuffle] and [shuffleMix].

### yxxy

Shuffle mask "yxxy".

Used by [shuffle] and [shuffleMix].

### yxxz

Shuffle mask "yxxz".

Used by [shuffle] and [shuffleMix].

### yxyw

Shuffle mask "yxyw".

Used by [shuffle] and [shuffleMix].

### yxyx

Shuffle mask "yxyx".

Used by [shuffle] and [shuffleMix].

### yxyy

Shuffle mask "yxyy".

Used by [shuffle] and [shuffleMix].

### yxyz

Shuffle mask "yxyz".

Used by [shuffle] and [shuffleMix].

### yxzw

Shuffle mask "yxzw".

Used by [shuffle] and [shuffleMix].

### yxzx

Shuffle mask "yxzx".

Used by [shuffle] and [shuffleMix].

### yxzy

Shuffle mask "yxzy".

Used by [shuffle] and [shuffleMix].

### yxzz

Shuffle mask "yxzz".

Used by [shuffle] and [shuffleMix].

### yyww

Shuffle mask "yyww".

Used by [shuffle] and [shuffleMix].

### yywx

Shuffle mask "yywx".

Used by [shuffle] and [shuffleMix].

### yywy

Shuffle mask "yywy".

Used by [shuffle] and [shuffleMix].

### yywz

Shuffle mask "yywz".

Used by [shuffle] and [shuffleMix].

### yyxw

Shuffle mask "yyxw".

Used by [shuffle] and [shuffleMix].

### yyxx

Shuffle mask "yyxx".

Used by [shuffle] and [shuffleMix].

### yyxy

Shuffle mask "yyxy".

Used by [shuffle] and [shuffleMix].

### yyxz

Shuffle mask "yyxz".

Used by [shuffle] and [shuffleMix].

### yyyw

Shuffle mask "yyyw".

Used by [shuffle] and [shuffleMix].

### yyyx

Shuffle mask "yyyx".

Used by [shuffle] and [shuffleMix].

### yyyy

Shuffle mask "yyyy".

Used by [shuffle] and [shuffleMix].

### yyyz

Shuffle mask "yyyz".

Used by [shuffle] and [shuffleMix].

### yyzw

Shuffle mask "yyzw".

Used by [shuffle] and [shuffleMix].

### yyzx

Shuffle mask "yyzx".

Used by [shuffle] and [shuffleMix].

### yyzy

Shuffle mask "yyzy".

Used by [shuffle] and [shuffleMix].

### yyzz

Shuffle mask "yyzz".

Used by [shuffle] and [shuffleMix].

### yzww

Shuffle mask "yzww".

Used by [shuffle] and [shuffleMix].

### yzwx

Shuffle mask "yzwx".

Used by [shuffle] and [shuffleMix].

### yzwy

Shuffle mask "yzwy".

Used by [shuffle] and [shuffleMix].

### yzwz

Shuffle mask "yzwz".

Used by [shuffle] and [shuffleMix].

### yzxw

Shuffle mask "yzxw".

Used by [shuffle] and [shuffleMix].

### yzxx

Shuffle mask "yzxx".

Used by [shuffle] and [shuffleMix].

### yzxy

Shuffle mask "yzxy".

Used by [shuffle] and [shuffleMix].

### yzxz

Shuffle mask "yzxz".

Used by [shuffle] and [shuffleMix].

### yzyw

Shuffle mask "yzyw".

Used by [shuffle] and [shuffleMix].

### yzyx

Shuffle mask "yzyx".

Used by [shuffle] and [shuffleMix].

### yzyy

Shuffle mask "yzyy".

Used by [shuffle] and [shuffleMix].

### yzyz

Shuffle mask "yzyz".

Used by [shuffle] and [shuffleMix].

### yzzw

Shuffle mask "yzzw".

Used by [shuffle] and [shuffleMix].

### yzzx

Shuffle mask "yzzx".

Used by [shuffle] and [shuffleMix].

### yzzy

Shuffle mask "yzzy".

Used by [shuffle] and [shuffleMix].

### yzzz

Shuffle mask "yzzz".

Used by [shuffle] and [shuffleMix].

### zwww

Shuffle mask "zwww".

Used by [shuffle] and [shuffleMix].

### zwwx

Shuffle mask "zwwx".

Used by [shuffle] and [shuffleMix].

### zwwy

Shuffle mask "zwwy".

Used by [shuffle] and [shuffleMix].

### zwwz

Shuffle mask "zwwz".

Used by [shuffle] and [shuffleMix].

### zwxw

Shuffle mask "zwxw".

Used by [shuffle] and [shuffleMix].

### zwxx

Shuffle mask "zwxx".

Used by [shuffle] and [shuffleMix].

### zwxy

Shuffle mask "zwxy".

Used by [shuffle] and [shuffleMix].

### zwxz

Shuffle mask "zwxz".

Used by [shuffle] and [shuffleMix].

### zwyw

Shuffle mask "zwyw".

Used by [shuffle] and [shuffleMix].

### zwyx

Shuffle mask "zwyx".

Used by [shuffle] and [shuffleMix].

### zwyy

Shuffle mask "zwyy".

Used by [shuffle] and [shuffleMix].

### zwyz

Shuffle mask "zwyz".

Used by [shuffle] and [shuffleMix].

### zwzw

Shuffle mask "zwzw".

Used by [shuffle] and [shuffleMix].

### zwzx

Shuffle mask "zwzx".

Used by [shuffle] and [shuffleMix].

### zwzy

Shuffle mask "zwzy".

Used by [shuffle] and [shuffleMix].

### zwzz

Shuffle mask "zwzz".

Used by [shuffle] and [shuffleMix].

### zxww

Shuffle mask "zxww".

Used by [shuffle] and [shuffleMix].

### zxwx

Shuffle mask "zxwx".

Used by [shuffle] and [shuffleMix].

### zxwy

Shuffle mask "zxwy".

Used by [shuffle] and [shuffleMix].

### zxwz

Shuffle mask "zxwz".

Used by [shuffle] and [shuffleMix].

### zxxw

Shuffle mask "zxxw".

Used by [shuffle] and [shuffleMix].

### zxxx

Shuffle mask "zxxx".

Used by [shuffle] and [shuffleMix].

### zxxy

Shuffle mask "zxxy".

Used by [shuffle] and [shuffleMix].

### zxxz

Shuffle mask "zxxz".

Used by [shuffle] and [shuffleMix].

### zxyw

Shuffle mask "zxyw".

Used by [shuffle] and [shuffleMix].

### zxyx

Shuffle mask "zxyx".

Used by [shuffle] and [shuffleMix].

### zxyy

Shuffle mask "zxyy".

Used by [shuffle] and [shuffleMix].

### zxyz

Shuffle mask "zxyz".

Used by [shuffle] and [shuffleMix].

### zxzw

Shuffle mask "zxzw".

Used by [shuffle] and [shuffleMix].

### zxzx

Shuffle mask "zxzx".

Used by [shuffle] and [shuffleMix].

### zxzy

Shuffle mask "zxzy".

Used by [shuffle] and [shuffleMix].

### zxzz

Shuffle mask "zxzz".

Used by [shuffle] and [shuffleMix].

### zyww

Shuffle mask "zyww".

Used by [shuffle] and [shuffleMix].

### zywx

Shuffle mask "zywx".

Used by [shuffle] and [shuffleMix].

### zywy

Shuffle mask "zywy".

Used by [shuffle] and [shuffleMix].

### zywz

Shuffle mask "zywz".

Used by [shuffle] and [shuffleMix].

### zyxw

Shuffle mask "zyxw".

Used by [shuffle] and [shuffleMix].

### zyxx

Shuffle mask "zyxx".

Used by [shuffle] and [shuffleMix].

### zyxy

Shuffle mask "zyxy".

Used by [shuffle] and [shuffleMix].

### zyxz

Shuffle mask "zyxz".

Used by [shuffle] and [shuffleMix].

### zyyw

Shuffle mask "zyyw".

Used by [shuffle] and [shuffleMix].

### zyyx

Shuffle mask "zyyx".

Used by [shuffle] and [shuffleMix].

### zyyy

Shuffle mask "zyyy".

Used by [shuffle] and [shuffleMix].

### zyyz

Shuffle mask "zyyz".

Used by [shuffle] and [shuffleMix].

### zyzw

Shuffle mask "zyzw".

Used by [shuffle] and [shuffleMix].

### zyzx

Shuffle mask "zyzx".

Used by [shuffle] and [shuffleMix].

### zyzy

Shuffle mask "zyzy".

Used by [shuffle] and [shuffleMix].

### zyzz

Shuffle mask "zyzz".

Used by [shuffle] and [shuffleMix].

### zzww

Shuffle mask "zzww".

Used by [shuffle] and [shuffleMix].

### zzwx

Shuffle mask "zzwx".

Used by [shuffle] and [shuffleMix].

### zzwy

Shuffle mask "zzwy".

Used by [shuffle] and [shuffleMix].

### zzwz

Shuffle mask "zzwz".

Used by [shuffle] and [shuffleMix].

### zzxw

Shuffle mask "zzxw".

Used by [shuffle] and [shuffleMix].

### zzxx

Shuffle mask "zzxx".

Used by [shuffle] and [shuffleMix].

### zzxy

Shuffle mask "zzxy".

Used by [shuffle] and [shuffleMix].

### zzxz

Shuffle mask "zzxz".

Used by [shuffle] and [shuffleMix].

### zzyw

Shuffle mask "zzyw".

Used by [shuffle] and [shuffleMix].

### zzyx

Shuffle mask "zzyx".

Used by [shuffle] and [shuffleMix].

### zzyy

Shuffle mask "zzyy".

Used by [shuffle] and [shuffleMix].

### zzyz

Shuffle mask "zzyz".

Used by [shuffle] and [shuffleMix].

### zzzw

Shuffle mask "zzzw".

Used by [shuffle] and [shuffleMix].

### zzzx

Shuffle mask "zzzx".

Used by [shuffle] and [shuffleMix].

### zzzy

Shuffle mask "zzzy".

Used by [shuffle] and [shuffleMix].

### zzzz

Shuffle mask "zzzz".

Used by [shuffle] and [shuffleMix].

## 实例属性

### signMask

no setter
The sign bits of each lane as single bits.

The sign bits of each lane's 32-bit floating point value are stored in the low four bits of this value:

- The [x] lane in bit 0.
- The [y] lane in bit 1.
- The [z] lane in bit 2.
- The [w] lane in bit 3.

### w

no setter
The value of the "w" lane.

### x

no setter
The value of the "x" lane.

### y

no setter
The value of the "y" lane.

### z

no setter
The value of the "z" lane.

## 实例方法

### abs

```dart
Float32x4 abs()
```

Lane-wise conversion to absolute value.

Converts each lane's value to a non-negative value by negating the value if it is negative, and keeping the original value if it is not negative.

Returns the result for each lane.

### clamp

```dart
Float32x4 clamp(Float32x4 lowerLimit, Float32x4 upperLimit)
```

Lane-wise clamp to a range.

Clamps the value of each lane to a minimum value of the corresponding lane of [lowerLimit] and a maximum value of the corresponding lane of [upperLimit]. If the original value is lower than the minimum value, the result is the minimum value, and if original value is greater than the maximum value, the result is the maximum value. The result is unspecified if the maximum value is lower than the minimum value, or if any of the three values is a NaN value, other than that the result will be one of those three values, or possibly a different NaN value if any value is a NaN value.

Returns the result for each lane.

### equal

```dart
Int32x4 equal(Float32x4 other)
```

Lane-wise equals comparison.

Compares the 32-bit floating point value of each lane of this to the value of the corresponding lane of [other], using 32-bit floating point comparison. _For floating point comparisons, a comparison with a NaN value is always false, and -0.0 (negative zero) is considered equal to 0.0 (positive zero), and not less strictly than it._ The result for a lane is a 32-bit signed integer which is -1 (all bits set) if the value from this object is _equal to_ the value from [other], and the result is 0 (all bits cleared) if not, including if either value is a NaN value.

Returns four values that are always either 0 or -1.

### greaterThan

```dart
Int32x4 greaterThan(Float32x4 other)
```

Lane-wise greater-than comparison.

Compares the 32-bit floating point value of each lane of this to the value of the corresponding lane of [other], using 32-bit floating point comparison. _For floating point comparisons, a comparison with a NaN value is always false, and -0.0 (negative zero) is considered equal to 0.0 (positive zero), and not less strictly than it._ The result for a lane is a 32-bit signed integer which is -1 (all bits set) if the value from this object is _greater than_ the value from [other], and the result is 0 (all bits cleared) if not, including if either value is a NaN value.

Returns four values that are always either 0 or -1.

### greaterThanOrEqual

```dart
Int32x4 greaterThanOrEqual(Float32x4 other)
```

Lane-wise greater-than-or-equal comparison.

Compares the 32-bit floating point value of each lane of this to the value of the corresponding lane of [other], using 32-bit floating point comparison. _For floating point comparisons, a comparison with a NaN value is always false, and -0.0 (negative zero) is considered equal to 0.0 (positive zero), and not less strictly than it._ The result for a lane is a 32-bit signed integer which is -1 (all bits set) if the value from this object is _greater than or equal to_ the value from [other], and the result is 0 (all bits cleared) if not, including if either value is a NaN value.

Returns four values that are always either 0 or -1.

### lessThan

```dart
Int32x4 lessThan(Float32x4 other)
```

Lane-wise less-than comparison.

Compares the 32-bit floating point value of each lane of this to the value of the corresponding lane of [other], using 32-bit floating point comparison. _For floating point comparisons, a comparison with a NaN value is always false, and -0.0 (negative zero) is considered equal to 0.0 (positive zero), and not less strictly than it._ The result for a lane is a 32-bit signed integer which is -1 (all bits set) if the value from this object is _less than_ the value from [other], and the result is 0 (all bits cleared) if not, including if either value is a NaN value.

Returns four values that are always either 0 or -1.

### lessThanOrEqual

```dart
Int32x4 lessThanOrEqual(Float32x4 other)
```

Lane-wise less-than-or-equal comparison.

Compares the 32-bit floating point value of each lane of this to the value of the corresponding lane of [other], using 32-bit floating point comparison. _For floating point comparisons, a comparison with a NaN value is always false, and -0.0 (negative zero) is considered equal to 0.0 (positive zero), and not less strictly than it._ The result for a lane is a 32-bit signed integer which is -1 (all bits set) if the value from this object is _less than or equal to_ the value from [other], and the result is 0 (all bits cleared) if not, including if either value is a NaN value.

Returns four values that are always either 0 or -1.

### max

```dart
Float32x4 max(Float32x4 other)
```

Lane-wise maximum.

For each lane select the greater of the lane value of this and [other].

The result is the greater of the two lane values if either is greater. The result is unspecified if either lane contains a NaN value or if the values are -0.0 and 0.0, so that neither value is smaller or greater than the other. Different platforms may give different results in those cases, but always one of the lane values.

Returns the result for each lane.

### min

```dart
Float32x4 min(Float32x4 other)
```

Lane-wise minimum.

For each lane select the lesser of the lane value of this and [other].

The result is the lesser of the two lane values if either is lesser. The result is unspecified if either lane contains a NaN value or if the values are -0.0 and 0.0, so that neither value is smaller or greater than the other. Different platforms may give different results in those cases, but always one of the lane values.

Returns the result for each lane.

### notEqual

```dart
Int32x4 notEqual(Float32x4 other)
```

Lane-wise not-equals comparison.

Compares the 32-bit floating point value of each lane of this to the value of the corresponding lane of [other], using 32-bit floating point comparison. _For floating point comparisons, a comparison with a NaN value is always false, and -0.0 (negative zero) is considered equal to 0.0 (positive zero), and not less strictly than it._ The result for a lane is a 32-bit signed integer which is -1 (all bits set) if the value from this object is _not equal to_ the value from [other], and the result is 0 (all bits cleared) if not, including if either value is a NaN value.

Returns four values that are always either 0 or -1.

### reciprocal

```dart
Float32x4 reciprocal()
```

Lane-wise reciprocal.

For each lane compute the result of dividing 1.0 by the lane's value.

If the value is a NaN value, so is the result. If the value is infinite, the result is a zero value with the same sign. If the value is zero, the result is infinite with the same sign. Otherwise the result is an approximation of the mathematical result of dividing 1 by the (finite, non-zero) value of the lane.

Returns the result for each lane.

### reciprocalSqrt

```dart
Float32x4 reciprocalSqrt()
```

Lane-wise approximation of reciprocal square root.

Approximates the same result as [reciprocal] followed by [sqrt], or [sqrt] followed by [reciprocal], but may be more precise and/or efficient due to computing the result directly, rather than not creating a an intermediate result, and possibly by working entirely at a reduced precision.

The result can differ between platforms due to differences in approximation and precision, and for values where the order of [sqrt] and [reciprocal] makes a difference. The latter applies specifically to `-0.0` where `sqrt(-0.0)` is defined to be -0.0, and `reciprocal` of that is -Infinity. In the opposite order it computes `sqrt` of -Infinity which is NaN.

### scale

```dart
Float32x4 scale(double scale)
```

Lane-wise multiplication by [scale].

Returns a result where each lane is the result of multiplying the corresponding lane of this value with [scale]. This can happen either by converting the lane value to a 64-bit floating point value, multiplying it with [scale] and converting the result back to a 32-bit floating point value, or by converting [scale] to a 32-bit floating point value and performing a 32-bit floating point multiplication.

In the latter case it is equivalent to `thisValue * Float32x4.splat(s)`.

### shuffle

```dart
Float32x4 shuffle(int mask)
```

Shuffle the lane values based on the [mask].

The [mask] must be one of the 256 shuffle masks from [xxxx] to [wwww].

Creates a new [Float32x4] whose lane values are taken from the lanes of this value based on the lanes of the shuffle mask, with the result's [x] lane being taken from the lane of the first letter of the shuffle mask's name, the [y] lane from the second letter, [z] lane from the third letter and [w] lane from the fourth letter.

For example, the shuffle mask [wxyz] creates a new `Float32x4` whose [x] lane is the [w] lane of this value, because the first letter of the shuffle mask's name, `wxyz` is "w". Then the `y`, `z` and `w` lanes of the result are the values of the `x`, `y` and `z` lanes of this value.

The [xyzw] "identity shuffle" mask gives a result with the same lanes as the original.

Some masks preserve the values of all lanes, but may permute them. Other masks duplicates some lanes and discards the values of others.

For example, doing `v1.shuffle(yyyy)` is equivalent to `Float32x4.splat(v1.y)`.

### shuffleMix

```dart
Float32x4 shuffleMix(Float32x4 other, int mask)
```

Mixes lanes chosen from two [Float32x4] values using a [mask].

Creates a new [Float32x4] where the [x] and [y] lanes are chosen from the lanes of this value selected by the first two letters of the [mask]'s name, and the [z] and [w] lanes are the lanes of [other] selected by the last two letters of the `mask`'s name.

For example, `v1.shuffleMix(v2, Float32x4.xyzw)` is equivalent to `Float32x4(v1.x, v1.y, v2.z, v2.w)`.

If [other] is the same value as this `Float32x4`, this function is the same as [shuffle]. That is, doing `v1.shuffleMix(v1, mask)` is equivalent to `v1.shuffle(mask)`.

### sqrt

```dart
Float32x4 sqrt()
```

Lane-wise square root.

For each lane compute the 32-bit floating point square root of the lane's value.

The result for a lane is a NaN value if the original value is less than zero or if it is a NaN value. The result for a negative zero, -0.0, is the same value again. The result for positive infinity is positive infinity. Otherwise the result is a positive value which approximates the mathematical square root of the original value.

Returns the result for each lane.

### withW

```dart
Float32x4 withW(double w)
```

This value, but with the value of the [Float32x4.w] lane set to [w].

Returns a new [Float32x4] with the same values for the [x], [y] and [z] lanes as this value, and with a [Float32x4.w] lane having the value [w] converted to a 32-bit floating point number.

### withX

```dart
Float32x4 withX(double x)
```

This value, but with the value of the [Float32x4.x] lane set to [x].

Returns a new [Float32x4] with the same values for the [y], [z] and [w] lanes as this value, and with a [Float32x4.x] lane having the value [x] converted to a 32-bit floating point number.

### withY

```dart
Float32x4 withY(double y)
```

This value, but with the value of the [Float32x4.y] lane set to [y].

Returns a new [Float32x4] with the same values for the [x], [z] and [w] lanes as this value, and with a [Float32x4.y] lane having the value [y] converted to a 32-bit floating point number.

### withZ

```dart
Float32x4 withZ(double z)
```

This value, but with the value of the [Float32x4.z] lane set to [z].

Returns a new [Float32x4] with the same values for the [x], [y] and [w] lanes as this value, and with a [Float32x4.z] lane having the value [z] converted to a 32-bit floating point number.

## 操作符

### *

```dart
Float32x4 operator *(Float32x4 other)
```

Lane-wise multiplication.

Multiplies the value of each lane of this value with the value of the corresponding lane of [other].

Returns the result for each lane.

### +

```dart
Float32x4 operator +(Float32x4 other)
```

Lane-wise addition.

Adds the value of each lane of this value to the value of the corresponding lane of [other].

Returns the result for each lane.

### -

```dart
Float32x4 operator -()
```

Lane-wise negation.

Returns a result where each lane is the negation of the corresponding lane of this value.

### -

```dart
Float32x4 operator -(Float32x4 other)
```

Lane-wise subtraction.

Subtracts the value of each lane of [other] from the value of the corresponding lane of this value.

Returns the result for each lane.

### /

```dart
Float32x4 operator /(Float32x4 other)
```

Lane-wise division.

Divides the value of each lane of this value with the value of the corresponding lane of [other].

Returns the result for each lane.
