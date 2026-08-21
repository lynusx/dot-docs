---
title: showSearch
slug: showSearch-function
---

```dart
Future<T?> showSearch({
  required BuildContext context,
  required SearchDelegate<T> delegate,
  String? query = '',
  bool useRootNavigator = false,
  bool maintainState = false,
})
```

显示一个全屏搜索页面，并在页面关闭时返回用户选中的搜索结果。

搜索页面由一个带搜索框的应用栏和一个正文区域组成，正文区域可以显示建议的搜索查询词，也可以显示搜索结果。

搜索页面的外观由传入的 `delegate` 决定。初始查询字符串由 `query` 给出，默认为空字符串。当 `query` 设置为 null 时，会使用 `delegate.query` 作为初始查询词。

此方法返回选中的搜索结果，该结果可以在 [SearchDelegate.close] 调用中设置。如果搜索页面通过系统返回按钮关闭，则返回 null。

同一个 [SearchDelegate] 只能关联一次处于活动状态的 [showSearch] 调用。若要将同一个委托实例复用于另一次 [showSearch] 调用，需先调用 [SearchDelegate.close]。

`useRootNavigator` 参数用于决定将搜索页面推入距离给定 `context` 最远还是最近的 [Navigator]。默认情况下 `useRootNavigator` 为 `false`，此方法创建的搜索页面路由会被推入距离给定 `context` 最近的导航器。此参数不能为 `null`。

`maintainState` 参数用于决定该路由在处于非活动状态时是否仍保留在内存中（更多细节参见 [ModalRoute.maintainState]）。`maintainState` 默认为 `false`。

如果触发此过渡效果的页面顶部包含一个 [AppBar]，并且过渡是从属于 [AppBar.actions] 的 [IconButton] 触发的，那么此方法触发的搜索页面过渡效果看起来会最佳。可以利用 [SearchDelegate.transitionAnimation] 提供的动画，在搜索页面淡入或淡出的同时，为底层页面触发额外的动画。这常用于在 [AppBar.leading] 位置为 [AnimatedIcon] 添加动画，例如从汉堡菜单图标变为用于退出搜索页面的返回箭头图标。

## 处理表情符号及其他复杂字符

{@macro flutter.widgets.EditableText.onChanged}

另请参阅：

- [SearchDelegate]，用于定义搜索页面的内容。
