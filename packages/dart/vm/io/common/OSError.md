---
title: OSError
slug: OSError-class
---

An [Exception] holding information about an error from the operating system.

## 构造函数

### new

```dart
const OSError([String message = "", int errorCode = noErrorCode])
```

Creates an OSError object from a message and an errorCode.

## 静态属性

### noErrorCode

Constant used to indicate that no OS error code is available.

## 实例属性

### errorCode

Error code supplied by the operating system.

Will have the value [OSError.noErrorCode] if there is no error code associated with the error.

### message

Error message supplied by the operating system. This will be empty if no message is associated with the error.

## 实例方法

### toString

```dart
String toString()
```

Converts an OSError object to a string representation.
