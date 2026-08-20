---
title: Abi
slug: Abi-class
---

应用二进制接口（ABI）。

ABI 定义了数据的内存布局以及原生代码的函数调用协议，通常由操作系统针对其所支持的每种架构分别定义。

Dart VM 可以在多种操作系统和架构上运行，受支持的 ABI 用 `Abi` 对象表示。所有受支持的 ABI 参见 [values]。

## 构造函数

### _

```dart
const Abi._(_Architecture _architecture, _OS _os)
```

该构造函数是私有的，这样才能将 [Abi.values] 用作不透明的标记。

### current

```dart
Abi.current()
```

Dart VM 当前运行所在的 ABI。

## 静态属性

### androidArm

Android 平台上 Arm 架构的应用二进制接口。

### androidArm64

Android 平台上 Arm64 架构的应用二进制接口。

### androidIA32

Android 平台上 IA32 架构的应用二进制接口。

### androidRiscv64

Android 平台上 64 位 RISC-V 的应用二进制接口。

### androidX64

Android 平台上 X64 架构的应用二进制接口。

### fuchsiaArm64

Fuchsia 平台上 Arm64 架构的应用二进制接口。

### fuchsiaRiscv64

Fuchsia 平台上 Riscv64 架构的应用二进制接口。

### fuchsiaX64

Fuchsia 平台上 X64 架构的应用二进制接口。

### iosArm

iOS 平台上 Arm 架构的应用二进制接口。

### iosArm64

iOS 平台上 Arm64 架构的应用二进制接口。

### iosX64

iOS 平台上 X64 架构的应用二进制接口。

### linuxArm

Linux 平台上 Arm 架构的应用二进制接口。

不区分硬浮点（hard fp）和软浮点（soft fp）。目前没有需要区分两者的 Abi 使用场景。

### linuxArm64

Linux 平台上 Arm64 架构的应用二进制接口。

### linuxIA32

Linux 平台上 IA32 架构的应用二进制接口。

### linuxRiscv32

Linux 平台上 32 位 RISC-V 的应用二进制接口。

### linuxRiscv64

Linux 平台上 64 位 RISC-V 的应用二进制接口。

### linuxX64

Linux 平台上 X64 架构的应用二进制接口。

### macosArm64

MacOS 平台上 Arm64 架构的应用二进制接口。

### macosX64

MacOS 平台上 X64 架构的应用二进制接口。

### values

DartVM 可以运行的所有 ABI。

不包含 `macosIA32`，因为已经不再支持 32 位 MacOS。

### windowsArm64

Windows 平台上 Arm64 架构的应用二进制接口。

### windowsIA32

Windows 平台上 IA32 架构的应用二进制接口。

### windowsX64

Windows 平台上 X64 架构的应用二进制接口。

## 实例方法

### toString

```dart
String toString()
```

重写
此 ABI 的字符串表示形式。

该字符串与 `Platform.version` 和 `dart --version` 中 “on” 部分的内容相同。
