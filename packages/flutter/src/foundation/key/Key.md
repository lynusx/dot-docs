---
title: Key
slug: Key-class
---

A [Key] is an identifier for [Widget]s, [Element]s and [SemanticsNode]s.

A new widget will only be used to update an existing element if its key is the same as the key of the current widget associated with the element.

Typically, if no key is provided, the default value is null, meaning the widget is considered unkeyed. In this case, Flutter matches widgets based on their [Widget.runtimeType] and position in the tree during rebuilds.

{@youtube 560 315 https://www.youtube.com/watch?v=kn0EOS-ZiIc}

Keys must be unique amongst the [Element]s with the same parent.

Subclasses of [Key] should either subclass [LocalKey] or [GlobalKey].

A common mistake is to rebuild the widget tree in such a way that Flutter attaches the incorrect State object to an unkeyed StatefulWidget. This can often be solved by using an appropriate [Key] on the [StatefulWidget].

See [ValueKey], which explains how that class can be used as a solution to a common case of this problem.

See also:

- [Widget.key], which discusses how widgets use keys.

## 构造函数

### new

```dart
const Key(String value)
```

Construct a [ValueKey<String>] with the given [String].

This is the simplest way to create keys.

### empty

```dart
const Key.empty()
```

Default constructor, used by subclasses.

Useful so that subclasses can call us, because the [Key.new] factory constructor shadows the implicit constructor.

