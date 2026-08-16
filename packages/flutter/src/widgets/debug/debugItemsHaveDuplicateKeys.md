---
title: debugItemsHaveDuplicateKeys
slug: debugItemsHaveDuplicateKeys-function
---

```dart
bool debugItemsHaveDuplicateKeys(Iterable<Widget> items)
```

断言给定的条目列表中是否存在重复的非空 key。

要调用此函数，请使用以下模式：

```dart
assert(!debugItemsHaveDuplicateKeys(items));
```

若需要专门用于父组件检查其子组件列表的版本，参见 [debugChildrenHaveDuplicateKeys]。

若断言被禁用，则此函数什么都不做，始终返回 false。
