---
title: ParameterMirror
slug: ParameterMirror-class
---

A [ParameterMirror] reflects a Dart formal parameter declaration.

## 实例属性

### defaultValue

no setter
Returns the default value of an optional parameter.

Returns an [InstanceMirror] on the (compile-time constant) default value for an optional parameter. If no default value is declared, it defaults to `null` and a mirror of `null` is returned.

Returns `null` for a required parameter.

### hasDefaultValue

no setter
Returns [:true:] if the reflectee has explicitly declared a default value. Otherwise returns [:false:].

### isNamed

no setter
Returns [:true:] if the reflectee is a named parameter. Otherwise returns [:false:].

### isOptional

no setter
Returns [:true:] if the reflectee is an optional parameter. Otherwise returns [:false:].

### type

no setter
A mirror on the type of this parameter.
