---
title: NestedScrollViewState
slug: NestedScrollViewState-class
---

The [State] for a [NestedScrollView].

The [ScrollController]s, [innerController] and [outerController], of the [NestedScrollView]'s children may be accessed through its state. This is useful for obtaining respective scroll positions in the [NestedScrollView].

If you want to access the inner or outer scroll controller of a [NestedScrollView], you can get its [NestedScrollViewState] by supplying a `GlobalKey<NestedScrollViewState>` to the [NestedScrollView.key] parameter).

{@tool dartpad}
[NestedScrollViewState] can be obtained using a [GlobalKey]. Using the following setup, you can access the inner scroll controller using `globalKey.currentState.innerController`.

** See code in examples/api/lib/widgets/nested_scroll_view/nested_scroll_view_state.0.dart **
{@end-tool}

## 实例属性

### innerController
no setter
The [ScrollController] provided to the [ScrollView] in [NestedScrollView.body].

Manipulating the [ScrollPosition] of this controller pushes the outer header sliver(s) up and out of view. The position of the [outerController] will be set to [ScrollPosition.maxScrollExtent], unless you use [ScrollPosition.setPixels].

See also:

- [outerController], which exposes the [ScrollController] used by the sliver(s) contained in [NestedScrollView.headerSliverBuilder].

### outerController
no setter
The [ScrollController] provided to the [ScrollView] in [NestedScrollView.headerSliverBuilder].

This is equivalent to [NestedScrollView.controller], if provided.

Manipulating the [ScrollPosition] of this controller pushes the inner body sliver(s) down. The position of the [innerController] will be set to [ScrollPosition.minScrollExtent], unless you use [ScrollPosition.setPixels]. Visually, the inner body will be scrolled to its beginning.

See also:

- [innerController], which exposes the [ScrollController] used by the [ScrollView] contained in [NestedScrollView.body].

