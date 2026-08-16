---
title: NestedScrollViewState
slug: NestedScrollViewState-class
---

[NestedScrollView] 对应的 [State]。

可以通过该 state 访问 [NestedScrollView] 子级的 [ScrollController]，即 [innerController] 和 [outerController]。这对于获取 [NestedScrollView] 中各自的滚动位置很有用。

如果想访问 [NestedScrollView] 的内层或外层滚动控制器，可以通过向 [NestedScrollView.key] 参数提供一个 `GlobalKey<NestedScrollViewState>`，来获取其 [NestedScrollViewState]。

{@tool dartpad}
可以使用 [GlobalKey] 获取 [NestedScrollViewState]。按照下面的示例设置，你可以通过 `globalKey.currentState.innerController` 访问内层滚动控制器。

** 参见 examples/api/lib/widgets/nested_scroll_view/nested_scroll_view_state.0.dart 中的代码 **
{@end-tool}

## 实例属性

### innerController

无 setter
提供给 [NestedScrollView.body] 中 [ScrollView] 的 [ScrollController]。

操纵该控制器的 [ScrollPosition] 会把外层头部的 sliver 向上推出视图。除非使用 [ScrollPosition.setPixels]，否则 [outerController] 的位置会被设为 [ScrollPosition.maxScrollExtent]。

另请参阅：

- [outerController]：公开了 [NestedScrollView.headerSliverBuilder] 中所含 sliver 所使用的 [ScrollController]。

### outerController

无 setter
提供给 [NestedScrollView.headerSliverBuilder] 中 [ScrollView] 的 [ScrollController]。

如果提供了 [NestedScrollView.controller]，则该控制器与之等价。

操纵该控制器的 [ScrollPosition] 会把内层 body 的 sliver 向下推。除非使用 [ScrollPosition.setPixels]，否则 [innerController] 的位置会被设为 [ScrollPosition.minScrollExtent]。从视觉上看，内层 body 会被滚动回其起始位置。

另请参阅：

- [innerController]：公开了 [NestedScrollView.body] 中所含 [ScrollView] 所使用的 [ScrollController]。
