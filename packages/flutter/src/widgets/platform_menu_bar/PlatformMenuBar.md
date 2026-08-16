---
title: PlatformMenuBar
slug: PlatformMenuBar-class
---

一种菜单栏，使用平台原生 API 来构建和渲染由 [PlatformMenu]/[PlatformMenuItem] 层级结构所描述的菜单。

该组件在 macOS 上尤其有用，因为系统菜单是每个应用必需的组成部分。Flutter 开箱即用地仅支持 macOS，但其他平台的支持可以通过插件提供，这些插件会在初始化时设置 [WidgetsBinding.platformMenuDelegate]。

[menus] 成员包含若干 [PlatformMenuItem]，用于配置平台菜单栏上各菜单的属性。

从 Flutter 的角度来看，该组件没有任何视觉表现，也不拦截任何事件：它的 build 函数只是简单地返回 [child]。这是因为菜单的所有渲染、快捷键以及事件处理都由宿主平台上的插件负责。它之所以是组件树的一部分，仅仅是为了给菜单数据提供一种便捷的刷新机制。

同一时刻，使用同一个 [PlatformMenuDelegate] 的 [PlatformMenuBar] 只能存在一个。如果检测到多个，会触发断言。

在该组件上调用 [toStringDeep] 时，得到的是 [PlatformMenuItem] 的树形结构，而不是组件树。

{@tool sample} 本示例展示了一个 [PlatformMenuBar]，其中包含一个单独的顶层菜单，该菜单包含三项内容：“About”、一个可切换的用于显示消息的菜单项、一个带有消息选项的级联子菜单，以及“Quit”。

**此示例仅在 macOS 上可用。**

** See code in examples/api/lib/material/platform_menu_bar/platform_menu_bar.0.dart **
{@end-tool}

使用以下代码同样可以在不借助组件树的情况下有效地管理这些菜单，但不建议将这种用法与 [PlatformMenuBar] 混用，因为组件树重建时会覆盖菜单配置：

```dart
List<PlatformMenuItem> menus = <PlatformMenuItem>[ /* Define menus... */ ];
WidgetsBinding.instance.platformMenuDelegate.setMenus(menus);
```

## 构造函数

### new

```dart
const PlatformMenuBar({
  Key? key,
  required List<PlatformMenuItem> menus,
  Widget? child,
})
```

创建一个 const 的 [PlatformMenuBar]。

[child] 和 [menus] 属性是必需的。

## 实例属性

### child

组件树中位于该组件之下的组件。

{@macro flutter.widgets.ProxyWidget.child}

### menus

作为 [PlatformMenuBar] 顶层子项的菜单项列表。

[menus] 成员包含若干 [PlatformMenuItem]。由于它们不是组件（widget），因此不会成为组件树的一部分。提供它们是为了配置平台菜单栏上各菜单的属性。

另外，Flutter 中的 Widget 是不可变的，因此直接使用诸如 `somePlatformMenuBarWidget.menus.add(...)` 之类的 `List` API 来修改 [menus] 会导致不正确的行为。每当需要修改菜单列表时，都应当提供一个新的 list 对象。
