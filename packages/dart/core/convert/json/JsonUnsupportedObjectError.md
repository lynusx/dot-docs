---
title: JsonUnsupportedObjectError
slug: JsonUnsupportedObjectError-class
---

Error thrown by JSON serialization if an object cannot be serialized.

The [unsupportedObject] field holds that object that failed to be serialized.

If an object isn't directly serializable, the serializer calls the `toJson` method on the object. If that call fails, the error will be stored in the [cause] field. If the call returns an object that isn't directly serializable, the [cause] is null.

## 实例属性

### cause

The exception thrown when trying to convert the object.

### partialResult

The partial result of the conversion, up until the error happened.

May be null.

### unsupportedObject

The object that could not be serialized.
