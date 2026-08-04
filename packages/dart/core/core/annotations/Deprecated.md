---
title: Deprecated
slug: Deprecated-class
---

The annotation `@Deprecated('migration')` marks a feature as deprecated.

The annotation [deprecated] is a shorthand for deprecating until an unspecified "next release" without migration instructions.

A feature can be any part of an API, from a full library to a single parameter.

The intent of the `@Deprecated` annotation is to inform authors who are currently using the feature, that they will soon need to stop using that feature in their code, even if the feature is currently still working correctly.

Deprecation is an early warning that the deprecated feature is scheduled to be removed at a later time, a time possibly specified in [message]. A deprecated feature should no longer be used, code using it will break at some point in the future. If existing code is using the feature, that code should be rewritten to no longer use the deprecated feature.

A deprecated feature should document how the same effect can be achieved in [message], so the programmer knows how to rewrite the code.

The `@Deprecated` annotation applies to libraries, top-level declarations (variables, getters, setters, functions, classes, mixins, extension and typedefs), class-level declarations (variables, getters, setters, methods, operators or constructors, whether static or not), named optional parameters and trailing optional positional parameters.

Deprecation applies transitively to parts of a deprecated feature:

- If a library is deprecated, so is every member of it.
- If a class is deprecated, so is every member of it.
- If a variable is deprecated, so are its implicit getter and setter.

If a feature is deprecated in a superclass, it is *not* automatically deprecated in a subclass as well. It is reasonable to remove a member from a superclass and retain it in a subclass, so it needs to be possible to deprecate the member only in the superclass.

A tool that processes Dart source code may report when:

- the code imports a deprecated library.
- the code exports a deprecated library, or any deprecated member of a non-deprecated library.
- the code refers statically to a deprecated declaration.
- the code uses a member of an object with a statically known type, where the member is deprecated on the interface of the static type.
- the code calls a method with an argument where the corresponding optional parameter is deprecated on the object's static type.

If the deprecated use is inside a library, class or method which is itself deprecated, the tool should not bother the user about it. A deprecated feature is expected to use other deprecated features.

## 构造函数

### new

```dart
const Deprecated(String? message)
```

Creates a deprecation annotation which specifies the migration path and expiration of the annotated feature.

The [message] is displayed as part of the warning. The message should be aimed at the programmer using the annotated feature, and should recommend an alternative (if available), and say when this feature is expected to be removed if that is sooner or later than the next major version.

### extend

```dart
const Deprecated.extend([String? message])
```

Creates an annotation which deprecates extending a class.

The annotation can be used on `class` declarations which can currently be extended, so they are not marked `final`, `sealed`, or `interface`, but where the ability to extend will be removed in a later release.

Any existing class declaration which `extends` the class will cause a warning that such use is deprecated. Does not affect classes which implement or mix in the annotated class (see [Deprecated.implement], [Deprecated.mixin], and [Deprecated.subclass]).

The annotation is not inherited by subclasses. If a public subclass will also become unextendable, which it will if the annotated declaration becomes `final` or `interface`, but not if it becomes `sealed`, then the subclass should deprecate extendability as well.

The [message], if given, is displayed as part of the warning. The message should be aimed at the programmer who owns the extending class, and should recommend an alternative (if available), and say when this functionality is expected to be removed if that is sooner or later than the next major version.

### implement

```dart
const Deprecated.implement([String? message])
```

Creates an annotation which deprecates implementing a class or mixin.

The annotation can be used on `class` or `mixin` declarations whose interface can currently be implemented, so they are not marked `final`, `sealed`, or `base`, but where the ability to implement will be removed in a later release.

Any existing class, mixin or enum declaration which `implements` the interface will cause a warning that such use is deprecated. Does not affect classes which extend or mix in the annotated class or mixin (see [Deprecated.extend], [Deprecated.mixin], and [Deprecated.subclass]).

The annotation is not inherited by subclasses. If a public subclass will also become unimplementable, which it will if the annotated declaration becomes `final` or `base`, but not if it becomes `sealed`, then the subclass should deprecate implementation as well.

The [message], if given, is displayed as part of the warning. The message should be aimed at the programmer who owns the implementing class, and should recommend an alternative (if available), and say when this functionality is expected to be removed if that is sooner or later than the next major version.

### instantiate

```dart
const Deprecated.instantiate([String? message])
```

Creates an annotation which deprecates instantiating a class.

The annotation can be used on `class` declarations which can currently be instantiated, so they are not marked `abstract` or `sealed`, but where the ability to instantiate will be removed in a later release.

Any existing code which instantiates the annotated class will cause a warning that such use is deprecated.

The [message], if given, is displayed as part of the warning. The message should be aimed at the programmer who owns the instantiating code, and should recommend an alternative (if available), and say when this functionality is expected to be removed if that is sooner or later than the next major version.

### mixin

```dart
const Deprecated.mixin([String? message])
```

Creates an annotation which deprecates mixing in a class.

The annotation can be used on `class` declarations which can currently be mixed in, so they are marked `mixin`, but where the ability to mix in will be removed in a later release.

Any existing class declaration which mixes in the annotated class will cause a warning that such use is deprecated. Does not affect classes which extend or implement the annotated class (see [Deprecated.extend], [Deprecated.implement] and [Deprecated.subclass]).

The [message], if given, is displayed as part of the warning. The message should be aimed at the programmer who owns the class which mixes in the annotated class, and should recommend an alternative (if available), and say when this functionality is expected to be removed if that is sooner or later than the next major version.

### optional

```dart
const Deprecated.optional([String? message])
```

Creates an annotation which deprecates omitting an argument for the annotated parameter.

The annotation can be used on optional parameters of methods, constructors, or top-level functions, indicating the parameter will be required in a later release.

Any call to a function which does not pass a value for the annotated parameter will cause a warning that such omission is deprecated.

The annotation is not inherited in method overrides.

The [message], if given, is displayed as part of the warning. The message should be aimed at the programmer who is calling the function with the annotated parameter, and should recommend an alternative (if available), and say when this functionality is expected to be removed if that is sooner or later than the next major version.

### subclass

```dart
const Deprecated.subclass([String? message])
```

Creates an annotation which deprecates subclassing (implementing or extending) a class.

The annotation can be used on `class` and `mixin` declarations which can currently be subclassed, so they are not marked `final`, or `sealed`, but where the ability to subclass will be removed in a later release.

Any existing class declaration which `extends` or `implements` the annotated class or mixin will cause a warning that such use is deprecated. Does not affect classes which mix in the annotated class (see [Deprecated.extend], [Deprecated.implement] and [Deprecated.mixin]).

The annotation is not inherited by subclasses. If a public subclass will also become unsubclassable, which it will if the annotated declaration becomes `final`, but not if it becomes `sealed`, then the subclass should deprecate subclassability as well.

The [message], if given, is displayed as part of the warning. The message should be aimed at the programmer who owns the subclassing class, and should recommend an alternative (if available), and say when this functionality is expected to be removed if that is sooner or later than the next major version.

## 实例属性

### message
Message provided to the user when they use the deprecated feature.

The message should explain how to migrate away from the feature if an alternative is available, and when the deprecated feature is expected to be removed.

