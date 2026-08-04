---
title: debugChildrenHaveDuplicateKeys
slug: debugChildrenHaveDuplicateKeys-function
---

```dart
bool debugChildrenHaveDuplicateKeys(
  Widget parent,
  Iterable<Widget> children, {
  String? message,
})
```

Asserts if the given child list contains any duplicate non-null keys.

To invoke this function, use the following pattern:

```dart
class MyWidget extends StatelessWidget {
  MyWidget({ super.key, required this.children }) {
    assert(!debugChildrenHaveDuplicateKeys(this, children));
  }

  final List<Widget> children;

  // ...
}
```

If specified, the `message` overrides the default message.

For a version of this function that can be used in contexts where the list of items does not have a particular parent, see [debugItemsHaveDuplicateKeys].

Does nothing if asserts are disabled. Always returns false.

