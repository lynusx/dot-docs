---
title: PlatformMenuDelegate
slug: PlatformMenuDelegate-class
---

一个抽象委托类，可用于设置 [WidgetsBinding.platformMenuDelegate]，以提供对平台菜单的管理。

可以通过子类化此类，为管理 [PlatformMenuBar] 菜单提供不同于系统默认插件的菜单插件。

当 [PlatformMenuBar] 的菜单层级结构发生变化时，[setMenus] 方法允许设置新的菜单层级结构。

该委托不处理点击菜单项之后的结果，这部分留给 [PlatformMenuDelegate] 子类的实现者在其实现中自行处理。

该委托通常知道如何序列化 [PlatformMenu] 层级结构，通过通道发送该结构，并在菜单被调用、或子菜单被打开或关闭时，注册来自该通道的调用。

关于此类实现的示例，参见 [DefaultPlatformMenuDelegate]。

See also:

- [PlatformMenuBar]，为应用添加平台菜单栏的组件，使用 [setMenus] 将菜单发送到平台。
- [PlatformMenu]，用于描述带有子项、以级联菜单形式出现的菜单项的类。
- [PlatformMenuItem]，用于描述菜单层级结构中叶子节点的类。

## 构造函数

### new

```dart
const PlatformMenuDelegate()
```

一个 const 构造函数，使子类也能拥有 const 构造函数。

## 实例方法

### clearMenus

```dart
void clearMenus()
```

清除任何已存在的、由平台渲染的菜单，使应用没有任何菜单。

在使用 [setMenus] 更新菜单之前，不需要先调用此方法。

### debugLockDelegate

```dart
bool debugLockDelegate(BuildContext context)
```

此方法由 [PlatformMenuBar] 在其初始化时调用，用于确保同一时刻只有一个处于活跃状态。

[debugLockDelegate] 函数应当在首次调用 [setMenus] 之前调用。

如果成功获取锁，[debugLockDelegate] 会返回 true。

如果你实现的 [PlatformMenuDelegate] 只能拥有有限数量的活跃实例，请在重写此函数时强制实施这一限制。

另请参阅：

- [debugUnlockDelegate]，用于解锁该委托。

### debugUnlockDelegate

```dart
bool debugUnlockDelegate(BuildContext context)
```

此方法由 [PlatformMenuBar] 在其被销毁（dispose）时调用，以便让另一个实例可以接管。

如果 [debugUnlockDelegate] 成功解锁该委托，会返回 true。

另请参阅：

- [debugLockDelegate]，用于锁定该委托。

### setMenus

```dart
void setMenus(List<PlatformMenuItem> topLevelMenus)
```

为由平台渲染的菜单栏设置整个菜单层级结构。

`topLevelMenus` 参数是出现在菜单栏中的菜单列表，这些菜单本身也可以拥有子项。

要更新菜单层级结构或菜单项状态，可以使用修改后的层级结构调用 [setMenus]，它会覆盖此前的菜单状态。

另请参阅：

- [PlatformMenuBar]，为应用添加平台菜单栏的组件。
- [PlatformMenu]，用于描述带有子项、以级联菜单形式出现的菜单项的类。
- [PlatformMenuItem]，用于描述菜单层级结构中叶子节点的类。
