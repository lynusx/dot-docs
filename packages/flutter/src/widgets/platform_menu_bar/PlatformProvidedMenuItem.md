---
title: PlatformProvidedMenuItem
slug: PlatformProvidedMenuItem-class
---

这个类用于表示由平台提供的菜单项。

它可用于向平台菜单添加诸如 "About" 和 "Quit" 之类的菜单项。

[type] 枚举决定了要添加哪种平台定义的菜单。

在 macOS 平台上此类最为常用，因为标准菜单设置中包含许多不同类型的平台提供菜单项。

要判断某个 [PlatformProvidedMenuItem] 在特定平台上是否可用，可调用 [PlatformProvidedMenuItem.hasMenu]。

如果平台不支持给定的 [type]，该菜单项在发送到平台时会抛出 [ArgumentError]。

另请参阅：

- [PlatformMenuBar]：接收这些菜单项以将其纳入平台原生渲染的菜单栏。

## 构造函数

### new

```dart
const PlatformProvidedMenuItem({
  required PlatformProvidedMenuItemType type,
  bool enabled = true,
})
```

创建一个具有相应类型的 const [PlatformProvidedMenuItem]。如果平台不支持给定的默认菜单类型，则抛出异常。

[type] 参数是必需的。

## 静态方法

### hasMenu

```dart
bool hasMenu(PlatformProvidedMenuItemType menu)
```

检查当前平台是否支持给定的默认菜单类型。

## 实例属性

### enabled

若为 true，表示该 [PlatformProvidedMenuItem] 应被启用。

### type

该菜单项对应的默认菜单类型。

各可用类型见 [PlatformProvidedMenuItemType]。并非所有类型在每个平台上都可用。使用 [hasMenu] 判断当前平台是否具有给定的默认菜单项。

如果平台不支持给定的 [type]，该菜单项将在调试模式下抛出 [ArgumentError]。
