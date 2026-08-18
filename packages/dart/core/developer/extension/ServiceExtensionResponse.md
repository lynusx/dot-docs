---
title: ServiceExtensionResponse
slug: ServiceExtensionResponse-class
---

A response to a service protocol extension RPC.

If the RPC was successful, use [ServiceExtensionResponse.result], otherwise use [ServiceExtensionResponse.error].

## 构造函数

### error

```dart
ServiceExtensionResponse.error(int errorCode, String errorDetail)
```

Creates an error response to a service protocol extension RPC.

Requires [errorCode] to be [invalidParams] or between [extensionErrorMin] and [extensionErrorMax]. Requires [errorDetail] to be a JSON object encoded as a string. When forming the JSON-RPC message [errorDetail] will be inlined directly.

### result

```dart
ServiceExtensionResponse.result(String result)
```

Creates a successful response to a service protocol extension RPC.

Requires [result] to be a JSON object encoded as a string. When forming the JSON-RPC message [result] will be inlined directly.

## 静态属性

### extensionError

Generic extension error code.

### extensionErrorMax

Maximum extension provided error code.

### extensionErrorMin

Minimum extension provided error code.

### invalidParams

Invalid method parameter(s) error code.

## 实例属性

### errorCode

The error code associated with a failed service protocol extension RPC.

### errorDetail

The details of a failed service protocol extension RPC.

### result

The result of a successful service protocol extension RPC.

## 实例方法

### isError

```dart
bool isError()
```

Determines if this response represents an error.
