---
title: DeclarationMirror
slug: DeclarationMirror-class
---

A [DeclarationMirror] reflects some entity declared in a Dart program.

## 实例属性

### isPrivate

no setter
Whether this declaration is library private.

Always returns `false` for a library declaration, otherwise returns `true` if the declaration's name starts with an underscore character (`_`), and `false` if it doesn't.

### isTopLevel

no setter
Whether this declaration is top-level.

A declaration is considered top-level if its [owner] is a [LibraryMirror].

### location

no setter
The source location of this Dart language entity, or [:null:] if the entity is synthetic.

If the reflectee is a variable, the returned location gives the position of the variable name at its point of declaration.

If the reflectee is a library, class, typedef, function or type variable with associated metadata, the returned location gives the position of the first metadata declaration associated with the reflectee.

Otherwise:

If the reflectee is a library, the returned location gives the position of the keyword 'library' at the reflectee's point of declaration, if the reflectee is a named library, or the first character of the first line in the compilation unit defining the reflectee if the reflectee is anonymous.

If the reflectee is an abstract class, the returned location gives the position of the keyword 'abstract' at the reflectee's point of declaration. Otherwise, if the reflectee is a class, the returned location gives the position of the keyword 'class' at the reflectee's point of declaration.

If the reflectee is a typedef the returned location gives the position of the of the keyword 'typedef' at the reflectee's point of declaration.

If the reflectee is a function with a declared return type, the returned location gives the position of the function's return type at the reflectee's point of declaration. Otherwise. the returned location gives the position of the function's name at the reflectee's point of declaration.

This operation is optional and may throw an [UnsupportedError].

### metadata

no setter
A list of the metadata associated with this declaration.

Let _D_ be the declaration this mirror reflects. If _D_ is decorated with annotations _A1, ..., An_ where _n > 0_, then for each annotation _Ai_ associated with _D, 1 <= i <= n_, let _ci_ be the constant object specified by _Ai_. Then this method returns a list whose members are instance mirrors on _c1, ..., cn_. If no annotations are associated with _D_, then an empty list is returned.

If evaluating any of _c1, ..., cn_ would cause a compilation error the effect is the same as if a non-reflective compilation error had been encountered.

### owner

no setter
A mirror on the owner of this Dart language entity.

The owner is the declaration immediately surrounding the reflectee:

- For a library, the owner is [:null:].
- For a class declaration, typedef or top level function or variable, the owner is the enclosing library.
- For a mixin application `S with M`, the owner is the owner of `M`.
- For a constructor, the owner is the immediately enclosing class.
- For a method, instance variable or a static variable, the owner is the immediately enclosing class, unless the class is a mixin application `S with M`, in which case the owner is `M`. Note that `M` may be an invocation of a generic.
- For a parameter, local variable or local function the owner is the immediately enclosing function.

### qualifiedName

no setter
The fully-qualified name for this Dart language entity.

This name is qualified by the name of the owner. For instance, the qualified name of a method 'method' in class 'Class' in library 'library' is 'library.Class.method'.

Returns a [Symbol] constructed from a string representing the fully qualified name of the reflectee. Let _o_ be the [owner] of this mirror, let _r_ be the reflectee of this mirror, let _p_ be the fully qualified name of the reflectee of _o_, and let _s_ be the simple name of _r_ computed by [simpleName]. The fully qualified name of _r_ is the concatenation of _p_, '.', and _s_.

Because an isolate can contain more than one library with the same name (at different URIs), a fully-qualified name does not uniquely identify any language entity.

### simpleName

no setter
The simple name for this Dart language entity.

The simple name is in most cases the identifier name of the entity, such as 'myMethod' for a method, [:void myMethod() {...}:] or 'mylibrary' for a [:library 'mylibrary';:] declaration.
