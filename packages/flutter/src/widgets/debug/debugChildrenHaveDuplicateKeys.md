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

断言给定的子组件列表中是否存在重复的非空 key。

要调用此函数，请使用以下模式：

```dart
class MyWidget extends StatelessWidget {
  MyWidget({ super.key, required this.children }) {
    assert(!debugChildrenHaveDuplicateKeys(this, children));
  }

  final List<Widget> children;

  // ...
}
```

若指定了 `message`，则会覆盖默认消息。

若需要在条目列表没有特定父组件的场景中使用这个函数的另一版本，参见 [debugItemsHaveDuplicateKeys]。

若断言被禁用，则此函数什么都不做，始终返回 false。
