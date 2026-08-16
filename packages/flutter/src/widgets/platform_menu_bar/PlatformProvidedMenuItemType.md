---
title: PlatformProvidedMenuItemType
slug: PlatformProvidedMenuItemType-enum
---

列出可用于 [PlatformMenuBar] 中的、由平台提供的预置菜单。

这些菜单通常由平台提供，若不调用平台函数，Flutter 无法自行复现，但它们是该平台上的标准菜单。

例如 macOS 上的 "Quit" 或 "Services" 菜单项。并非所有平台都支持所有类型的菜单项。使用 [PlatformProvidedMenuItem.hasMenu] 来判断当前平台是否支持某个特定类型。

使用 [PlatformProvidedMenuItem] 类将这些菜单项添加到你的 [PlatformMenuBar] 中。

可以用 [PlatformProvidedMenuItem.hasMenu] 方法判断平台是否提供给定的菜单。

## 枚举值

### about

系统提供的 "About" 菜单项。

在 macOS 上，这是 `orderFrontStandardAboutPanel` 默认菜单。

### quit

系统提供的 "Quit" 菜单项。

在 macOS 上，这是 `terminate` 默认菜单。

激活该菜单项会退出应用。

### servicesSubmenu

系统提供的 "Services" 子菜单。

该子菜单提供系统所提供的应用服务列表。

此默认菜单仅在 macOS 上受支持。

### hide

系统提供的 "Hide" 菜单项。

该菜单项会隐藏应用窗口。

在 macOS 上，这是 `hide` 默认菜单。

此默认菜单仅在 macOS 上受支持。

### hideOtherApplications

系统提供的 "Hide Others" 菜单项。

该菜单项会隐藏其他应用窗口。

在 macOS 上，这是 `hideOtherApplications` 默认菜单。

此默认菜单仅在 macOS 上受支持。

### showAllApplications

系统提供的 "Show All" 菜单项。

该菜单项会显示所有被隐藏的应用窗口。

在 macOS 上，这是 `unhideAllApplications` 默认菜单。

此默认菜单仅在 macOS 上受支持。

### startSpeaking

系统提供的 "Start Dictation..." 菜单项。

该菜单项会让系统启动屏幕阅读器。

在 macOS 上，这是 `startSpeaking` 默认菜单。

此默认菜单目前仅在 macOS 上受支持。

### stopSpeaking

系统提供的 "Stop Dictation..." 菜单项。

该菜单项会让系统停止屏幕阅读器。

在 macOS 上，这是 `stopSpeaking` 默认菜单。

此默认菜单目前仅在 macOS 上受支持。

### toggleFullScreen

系统提供的 "Enter Full Screen" 菜单项。

该菜单项会让系统切换窗口的全屏模式。

在 macOS 上，这是 `toggleFullScreen` 默认菜单。

此默认菜单目前仅在 macOS 上受支持。

### minimizeWindow

系统提供的 "Minimize" 菜单项。

该菜单项会让系统最小化窗口。

在 macOS 上，这是 `performMiniaturize` 默认菜单。

此默认菜单目前仅在 macOS 上受支持。

### zoomWindow

系统提供的 "Zoom" 菜单项。

该菜单项会让系统放大窗口尺寸。

在 macOS 上，这是 `performZoom` 默认菜单。

此默认菜单目前仅在 macOS 上受支持。

### arrangeWindowsInFront

系统提供的 "Bring To Front" 菜单项。

该菜单项会让系统将该窗口堆叠到其他窗口之上。

在 macOS 上，这是 `arrangeInFront` 默认菜单。

此默认菜单目前仅在 macOS 上受支持。
