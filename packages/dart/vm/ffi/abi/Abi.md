---
title: Abi
slug: Abi-class
---

An application binary interface (ABI).

An ABI defines the memory layout of data and the function call protocol for native code. It is usually defined by the an operating system for each architecture that operating system runs on.

The Dart VM can run on a variety of operating systems and architectures. Supported ABIs are represented by `Abi` objects. See [values] for all the supported ABIs.

## 构造函数

### _

```dart
const Abi._(_Architecture _architecture, _OS _os)
```

The constructor is private so that we can use [Abi.values] as opaque tokens.

### current

```dart
Abi.current()
```

The ABI the Dart VM is currently running on.

## 静态属性

### androidArm

The application binary interface for Android on the Arm architecture.

### androidArm64

The application binary interface for Android on the Arm64 architecture.

### androidIA32

The application binary interface for Android on the IA32 architecture.

### androidRiscv64

The application binary interface for Android on 64-bit RISC-V.

### androidX64

The application binary interface for Android on the X64 architecture.

### fuchsiaArm64

The application binary interface for Fuchsia on the Arm64 architecture.

### fuchsiaRiscv64

The application binary interface for Fuchsia on the Riscv64 architecture.

### fuchsiaX64

The application binary interface for Fuchsia on the X64 architecture.

### iosArm

The application binary interface for iOS on the Arm architecture.

### iosArm64

The application binary interface for iOS on the Arm64 architecture.

### iosX64

The application binary interface for iOS on the X64 architecture.

### linuxArm

The application binary interface for Linux on the Arm architecture.

Does not distinguish between hard and soft fp. Currently, no uses of Abi require this distinction.

### linuxArm64

The application binary interface for linux on the Arm64 architecture.

### linuxIA32

The application binary interface for linux on the IA32 architecture.

### linuxRiscv32

The application binary interface for linux on 32-bit RISC-V.

### linuxRiscv64

The application binary interface for linux on 64-bit RISC-V.

### linuxX64

The application binary interface for linux on the X64 architecture.

### macosArm64

The application binary interface for MacOS on the Arm64 architecture.

### macosX64

The application binary interface for MacOS on the X64 architecture.

### values

The ABIs that the DartVM can run on.

Does not contain a `macosIA32`. We have stopped supporting 32-bit MacOS.

### windowsArm64

The application binary interface for Windows on the Arm64 architecture.

### windowsIA32

The application binary interface for Windows on the IA32 architecture.

### windowsX64

The application binary interface for Windows on the X64 architecture.

## 实例方法

### toString

```dart
String toString()
```

override
A string representation of this ABI.

The string is equal to the 'on' part from `Platform.version` and `dart --version`.
