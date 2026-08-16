---
title: DefaultPlatformMenuDelegate
slug: DefaultPlatformMenuDelegate-class
---

使用 'flutter/menu' 通道处理内置 macOS 平台菜单生成的平台菜单委托（platform menu delegate）。

当 [WidgetsBinding] 初始化时，该类的一个实例会默认被设置到 [WidgetsBinding.platformMenuDelegate] 上。

另请参阅：

- [PlatformMenuBar]，为应用添加平台菜单栏的组件。
- [PlatformMenu]，用于描述带有子项、以级联菜单形式出现的菜单项的类。
- [PlatformMenuItem]，用于描述菜单层级结构中叶子节点的类。

## 构造函数

### new

```dart
DefaultPlatformMenuDelegate({MethodChannel? channel})
```

创建一个 const 的 [DefaultPlatformMenuDelegate]。

可选参数 [channel] 用于定义与平台通信所使用的通道。如果未提供，则默认为 [SystemChannels.menu]。

## 实例属性

### channel

定义 [DefaultPlatformMenuDelegate] 用于与平台通信的通道。

默认值为 [SystemChannels.menu]。
