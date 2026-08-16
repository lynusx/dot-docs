---
title: TransitionDelegate
slug: TransitionDelegate-class
---

决定从 [Navigator.pages] 中添加和移除的页面如何过渡进入或离开屏幕的委托。

这个抽象类实现了 [Navigator] 在需要针对路由如何过渡进入或离开屏幕做出明确决策时所调用的 API。

要做出路由过渡决策，子类必须实现 [resolve]。

{@tool snippet}
下面的示例演示了如何实现一个子类：它总是不带动画过渡地移除或添加路由，并把被移除的路由放在列表顶部。

```dart
class NoAnimationTransitionDelegate extends TransitionDelegate<void> {
  @override
  Iterable<RouteTransitionRecord> resolve({
    required List<RouteTransitionRecord> newPageRouteHistory,
    required Map<RouteTransitionRecord?, RouteTransitionRecord> locationToExitingPageRoute,
    required Map<RouteTransitionRecord?, List<RouteTransitionRecord>> pageRouteToPagelessRoutes,
  }) {
    final List<RouteTransitionRecord> results = <RouteTransitionRecord>[];

    for (final RouteTransitionRecord pageRoute in newPageRouteHistory) {
      if (pageRoute.isWaitingForEnteringDecision) {
        pageRoute.markForAdd();
      }
      results.add(pageRoute);

    }
    for (final RouteTransitionRecord exitingPageRoute in locationToExitingPageRoute.values) {
      if (exitingPageRoute.isWaitingForExitingDecision) {
       exitingPageRoute.markForComplete();
       final List<RouteTransitionRecord>? pagelessRoutes = pageRouteToPagelessRoutes[exitingPageRoute];
       if (pagelessRoutes != null) {
         for (final RouteTransitionRecord pagelessRoute in pagelessRoutes) {
            pagelessRoute.markForComplete();
          }
       }
      }
      results.add(exitingPageRoute);

    }
    return results;
  }
}

```

{@end-tool}

另请参阅：

- [Navigator.transitionDelegate]，它使用此类来做出路由过渡决策。
- [DefaultTransitionDelegate]，它实现了决定路由如何过渡进入或离开屏幕的默认方式。

## 构造函数

### new

```dart
const TransitionDelegate()
```

创建一个委托，使子类能够创建常量类。

## 实例方法

### resolve

```dart
Iterable<RouteTransitionRecord> resolve({
  required List<RouteTransitionRecord> newPageRouteHistory,
  required Map<RouteTransitionRecord?, RouteTransitionRecord>
  locationToExitingPageRoute,
  required Map<RouteTransitionRecord?, List<RouteTransitionRecord>>
  pageRouteToPagelessRoutes,
})
```

当 [Navigator.pages] 更新时，[Navigator] 会调用此方法来决定路由如何过渡进入或离开屏幕。

`newPageRouteHistory` 列表按照本次更新完成后将出现在 [Navigator] 历史栈中的顺序，包含所有基于页面的路由。如果 `newPageRouteHistory` 中某个路由的 [RouteTransitionRecord.isWaitingForEnteringDecision] 为 true，就说明该路由需要一个关于如何过渡到 Navigator 上的明确决策。要做出决策，请调用 [RouteTransitionRecord.markForPush] 或 [RouteTransitionRecord.markForAdd]。

`locationToExitingPageRoute` 包含页面更新后要从路由历史中移除的、基于页面的路由。这个 Map 记录了要移除的基于页面的路由，以及该路由在更新前原始路由历史中的位置。键是紧挨在被移除路由下方的、以基于页面的路由表示的位置，值是要被移除的基于页面的路由。如果要移除的路由是最底层路由，位置就是 null。如果 `locationToExitingPageRoute` 中某个路由的 [RouteTransitionRecord.isWaitingForExitingDecision] 为 true，就说明该路由需要一个关于如何过渡离开 Navigator 的明确决策。要为一个被移除的路由做出决策，请调用 [RouteTransitionRecord.markForPop]、[RouteTransitionRecord.markForComplete]。`locationToExitingPageRoute` 中的路由也可能不需要决策。这种情况可能发生在这些路由已经在更早的页面更新中被出栈、目前仍在等待出栈动画完成的时候。在这种情况下，这些路由仍会被包含在 `locationToExitingPageRoute` 中，但它们的 [RouteTransitionRecord.isWaitingForExitingDecision] 为 false，不需要做出决策。

`pageRouteToPagelessRoutes` 记录了基于页面的路由及其关联的无页面路由。如果某个基于页面的路由正在等待退出决策，其关联的无页面路由也同样需要关于如何过渡离开屏幕的明确决策。

一旦所有决策都已做出，此方法必须将被移除的路由（无论是否需要决策）与 `newPageRouteHistory` 合并，并返回合并后的结果。结果中的顺序就是 [Navigator] 用于更新路由历史的顺序。返回的列表必须保持 `newPageRouteHistory` 中路由的相对顺序不变。而被移除的路由则可以自由插入返回列表中的任意位置，只要全部包含在内即可。

例如，考虑下面这种情况。

`newPageRouteHistory = [A, B, C]`

`locationToExitingPageRoute = {A -> D, C -> E}`

以下输出是有效的。

`result = [A, B ,C ,D ,E]` 有效。`result = [D, A, B ,C ,E]` 也有效，因为退出的路由可以插入到任意位置。

以下输出是无效的。

`result = [B, A, C ,D ,E]` 无效，因为 B 必须排在 A 之后。`result = [A, B, C ,E]` 无效，因为结果中必须包含 D。

另请参阅：

- [RouteTransitionRecord.markForPush]，它让路由带动画过渡地进入屏幕。
- [RouteTransitionRecord.markForAdd]，它让路由不带动画过渡地进入屏幕。
- [RouteTransitionRecord.markForPop]，它让路由带动画过渡地离开屏幕。
- [RouteTransitionRecord.markForComplete]，它完成该路由，并让它不带动画过渡地离开屏幕。
- [DefaultTransitionDelegate.resolve]，它实现了决定路由如何过渡进入或离开屏幕的默认方式。
