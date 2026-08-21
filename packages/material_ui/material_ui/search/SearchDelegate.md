---
title: SearchDelegate
slug: SearchDelegate-class
---

[showSearch] 所使用的委托，用于定义搜索页面的内容。

搜索页面始终会在顶部显示一个 [AppBar]，用户可以在其中输入搜索查询。搜索查询文本框前后显示的按钮可以通过 [SearchDelegate.buildLeading] 和 [SearchDelegate.buildActions] 进行自定义。此外，还可以通过 [SearchDelegate.buildBottom] 在 [AppBar] 底部放置一个组件。

[AppBar] 下方的主体部分可以显示建议查询（由 [SearchDelegate.buildSuggestions] 返回），或者——在用户提交一次搜索后——显示由 [SearchDelegate.buildResults] 返回的搜索结果。

[SearchDelegate.query] 始终包含用户当前输入的查询内容，应使用它来构建建议和结果。

可以调用 [SearchDelegate.showResults] 将结果显示到屏幕上，也可以调用 [SearchDelegate.showSuggestions] 返回显示建议。

一旦用户选择了某个搜索结果，应调用 [SearchDelegate.close] 将搜索页面从导航栈顶部移除，并将所选搜索结果通知给 [showSearch] 的调用方。

给定的 [SearchDelegate] 一次只能关联一个处于活动状态的 [showSearch] 调用。在将同一个委托实例用于另一次 [showSearch] 调用之前，应先调用 [SearchDelegate.close]。

## 处理表情符号及其他复杂字符

{@macro flutter.widgets.EditableText.onChanged}

## 构造函数

### new

```dart
SearchDelegate({
  String? searchFieldLabel,
  TextStyle? searchFieldStyle,
  InputDecorationTheme? searchFieldDecorationTheme,
  TextInputType? keyboardType,
  TextInputAction textInputAction = TextInputAction.search,
  bool autocorrect = true,
  bool enableSuggestions = true,
})
```

供子类调用的构造函数，子类可以指定 [searchFieldLabel]、[searchFieldStyle] 或 [searchFieldDecorationTheme] 中的一个、以及（或）[keyboardType] 和（或）[textInputAction]。[searchFieldLabel] 和 [searchFieldDecorationTheme] 中只能有一个非空。

<callout-box>

```dart
class CustomSearchHintDelegate extends SearchDelegate<String> {
  CustomSearchHintDelegate({
    required String hintText,
  }) : super(
    searchFieldLabel: hintText,
    keyboardType: TextInputType.text,
    textInputAction: TextInputAction.search,
  );

  @override
  Widget buildLeading(BuildContext context) => const Text('leading');

  @override
  PreferredSizeWidget buildBottom(BuildContext context) {
    return const PreferredSize(
       preferredSize: Size.fromHeight(56.0),
       child: Text('bottom'));
  }

  @override
  Widget buildSuggestions(BuildContext context) => const Text('suggestions');

  @override
  Widget buildResults(BuildContext context) => const Text('results');

  @override
  List<Widget> buildActions(BuildContext context) => <Widget>[];
}
```

</callout-box>

## 实例属性

### autocorrect

是否启用自动更正。

默认值为 true。

### automaticallyImplyLeading

{@macro material_ui.appbar.automaticallyImplyLeading}

### enableSuggestions

{@macro flutter.services.TextInputConfiguration.enableSuggestions}

### keyboardType

键盘所使用的操作按钮类型。

默认使用 [TextField] 中指定的默认值。

### leadingWidth

{@macro material_ui.appbar.leadingWidth}

### query

无 setter
[AppBar] 中显示的当前查询字符串。

用户通过键盘操作此字符串。

如果用户点击了 [buildSuggestions] 提供的某个建议，应通过 setter 将此字符串更新为该建议内容。

### query

更改当前的查询字符串。

以编程方式设置查询字符串会将光标移动到文本框的末尾。

### searchFieldDecorationTheme

用于配置搜索框视觉效果的 [InputDecorationTheme]。

[searchFieldStyle] 和 [searchFieldDecorationTheme] 中只能有一个非空。

### searchFieldLabel

搜索框为空时显示的提示文本。

如果此值设为 null，则改用 `MaterialLocalizations.of(context).searchFieldLabel` 的值。

### searchFieldStyle

[searchFieldLabel] 的样式。

如果此值设为 null，则改用所处环境中 [Theme] 的 [InputDecorationTheme.hintStyle] 的值。

[searchFieldStyle] 和 [searchFieldDecorationTheme] 中只能有一个非空。

### textInputAction

将软键盘配置为特定操作按钮的文本输入操作。

默认值为 [TextInputAction.search]。

### transitionAnimation

无 setter
搜索页面淡入或淡出时触发的 [Animation]。

此动画通常用于为 [buildLeading] 或 [buildActions] 返回的 [IconButton] 中的 [AnimatedIcon] 添加动画效果，也可用于为搜索页面下方路由中包含的 [IconButton] 添加动画效果。

## 实例方法

### appBarTheme

```dart
ThemeData appBarTheme(BuildContext context)
```

用于配置搜索页面的主题。

返回的 [ThemeData] 会用于包裹整个搜索页面，因此可以用它以适当的主题属性配置页面中的任何组件。

除非被重写，默认主题会将包含搜索输入框的 AppBar 配置为浅色主题下白色背景配黑色文本；在深色主题下，默认配置为深灰色背景配浅色文本。

另请参阅：

- [AppBarTheme]，用于配置 AppBar 的外观。
- [InputDecorationTheme]，用于配置搜索文本框的外观。

### buildActions

```dart
List<Widget>? buildActions(BuildContext context)
```

在 [AppBar] 中搜索查询之后显示的一组组件。

如果 [query] 非空，此处通常应包含一个按钮，用于清除查询内容，并在结果正显示时通过 [showSuggestions] 重新显示建议。

如果不需要显示任何组件，则返回 null。

另请参阅：

- [AppBar.actions]，此方法返回值的预期用途。

### buildBottom

```dart
PreferredSizeWidget? buildBottom(BuildContext context)
```

在 [AppBar] 底部横跨显示的组件。

默认返回 null，即不包含底部组件。

另请参阅：

- [AppBar.bottom]，此方法返回值的预期用途。

### buildFlexibleSpace

```dart
Widget? buildFlexibleSpace(BuildContext context)
```

在 [AppBar] 中显示的一个弹性空间组件。

默认返回 null，即不包含弹性空间组件。

另请参阅：

- [AppBar.flexibleSpace]，此方法返回值的预期用途。

### buildLeading

```dart
Widget? buildLeading(BuildContext context)
```

在 [AppBar] 中当前查询之前显示的一个组件。

通常是配置了 [BackButtonIcon] 的 [IconButton]，用于通过 [close] 退出搜索。也可以使用由 [transitionAnimation] 驱动的 [AnimatedIcon]，使其在搜索浮层淡入时从例如汉堡菜单图标动画变为返回按钮图标。

如果不需要显示任何组件，则返回 null。

另请参阅：

- [AppBar.leading]，此方法返回值的预期用途。

### buildResults

```dart
Widget buildResults(BuildContext context)
```

用户从搜索页面提交一次搜索后显示的结果。

可以使用 [query] 的当前值来确定用户搜索的内容。

此方法可能会针对同一查询被应用多次。如果 [buildResults] 方法的计算开销较大，可能需要为一个或多个查询缓存搜索结果。

通常，此方法会返回一个包含搜索结果的 [ListView]。当用户点击某个具体的搜索结果时，应以所选结果作为参数调用 [close]。这会关闭搜索页面，并将结果传回给 [showSearch] 最初的调用方。

### buildSuggestions

```dart
Widget buildSuggestions(BuildContext context)
```

用户在搜索框中输入查询时，在搜索页面主体部分显示的建议。

每当 [query] 的内容发生变化时，都会调用此委托方法。建议内容应基于当前的 [query] 字符串。如果查询字符串为空，比较好的做法是根据历史查询或当前上下文显示建议查询。

通常，此方法会返回一个 [ListView]，其中每条建议对应一个 [ListTile]。当调用 [ListTile.onTap] 时，应将 [query] 更新为对应的建议内容，并通过调用 [showResults] 显示结果页面。

### close

```dart
void close(BuildContext context, T result)
```

关闭搜索页面并返回到底层路由。

传入的 `result` 值会作为最初启动此次搜索的 [showSearch] 调用的返回值。

### dispose

```dart
void dispose()
```

释放相关资源。

### showResults

```dart
void showResults(BuildContext context)
```

从 [buildSuggestions] 返回的建议过渡到 [buildResults] 返回的 [query] 结果。

如果用户点击了 [buildSuggestions] 提供的某个建议，屏幕通常应过渡到显示该建议查询搜索结果的页面。可以通过调用此方法触发这一过渡。

另请参阅：

- [showSuggestions]，用于重新显示搜索建议。

### showSuggestions

```dart
void showSuggestions(BuildContext context)
```

从显示 [buildResults] 返回的结果过渡到显示 [buildSuggestions] 返回的建议。

调用此方法还会将输入焦点重新放回 [AppBar] 的搜索框中。

如果结果正在显示，可以使用此方法返回显示搜索建议。

另请参阅：

- [showResults]，用于显示搜索结果。
