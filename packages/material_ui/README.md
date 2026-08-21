# material_ui

Flutter 官方 Material Design 库，为 Flutter 应用实现了 Google 的
[Material Design](https://m3.material.io/) 设计体系。

`material_ui` 提供了一整套完整、现代的视觉组件、动效、排版、配色体系和主题工具，
可用于在各种屏幕尺寸上构建美观且无障碍的用户界面。

另请参阅
[`cupertino_ui`](https://github.com/flutter/packages/tree/main/packages/cupertino_ui)
包，这是 Flutter 官方的 iOS 及 macOS 风格设计库。

## 初次使用该包？

使用以下命令安装该包：

```dart
flutter add material_ui
```

有关使用 Flutter 与 `material_ui` 的信息，请参阅 Flutter 的
[入门指南](https://flutter.dev/getting-started/)。

## 将现有代码迁移到该包

独立的 `material_ui` 包此前是直接内置在 Flutter 核心框架中的，即
`package:flutter/material.dart`。现已从 [flutter/flutter](https://github.com/flutter/flutter)
仓库中解耦出来，迁移到 `flutter/packages` 中的新位置。

请按以下步骤迁移：

### 第 1 步：迁移导入

我们提供了一个数据驱动的 Dart fix 来帮助用户迁移。只需运行以下命令：

```sh
dart fix --apply --code=migrate_design_widgets
```

此命令等效于将 `material_ui` 添加到项目中，并将
`package:flutter/material.dart` 的导入替换为
`package:material_ui/material_ui.dart`。

### 第 2 步：迁移本地化（如有需要）

如果当前项目未使用 `flutter_localizations` 包中的 `GlobalMaterialLocalizations` 或
`GlobalCupertinoLocalizations` 类，则无需进行本步骤。对于需要迁移这些类的用户，
只需分别改用 `material_ui` 和 `cupertino_ui` 中的新版本类即可。

典型应用可以使用 `material_ui` 提供的以下本地化委托，涵盖 Flutter、Material 和
Cupertino 中的所有本地化字符串：

```dart
  localizationDelegates: GlobalMaterialLocalizations.delegates,
```

### 第 3 步：桥接旧版依赖（如有需要）

如果应用中使用的第三方包或子树仍然导入并依赖
`package:flutter/material.dart`，可以使用 `MaterialUiCompatibilityBridge` 桥接
`ThemeData` 和 `MaterialLocalizations`，使旧版组件能在现代组件树中正确解析。

使用 `MaterialApp.builder` 包裹应用：

```dart
import 'package:material_ui/material_ui.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      builder: (BuildContext context, Widget? child) {
        return MaterialUiCompatibilityBridge(child: child!);
      },
      home: const HomeScreen(),
    );
  }
}
```

也可以只包裹包含旧版组件的部分子树：

```dart
Scaffold(
  appBar: AppBar(title: const Text('Modern Screen')),
  body: MaterialUiCompatibilityBridge(
    child: LegacyPackageWidget(),
  ),
)
```

---

## 功能特性

`material_ui` 包包含了构建功能完整的 Material 应用所需的一切，例如：

- **应用结构与导航**：`MaterialApp`、`Scaffold`、`AppBar`、
  `NavigationBar`、`BottomSheet`、`TabBar`、`SearchAnchor`、`SearchBar`、`Dialog`
- **按钮与交互**：`ElevatedButton`、`TextButton`、`IconButton`、
  `FloatingActionButton`、`SegmentedButton`、`InkWell`、`MenuBar`
- **输入与选择**：`TextField`、`Checkbox`、`Radio`、`Switch`、`Slider`、
  `DropdownMenu`、`DatePicker`、`TimePicker`
- **展示与反馈**：`Card`、`Chip`、`ListTile`、`Badge`、`Divider`、
  `ProgressIndicator`、`SnackBar`、`Tooltip`、`CarouselView`、`VerticalDivider`
- **主题与配色**：`ThemeData`、`ColorScheme`、`TextTheme`、动态取色生成、
  Material 3 设计令牌、排版以及动效缓动曲线
- **国际化**：`MaterialLocalizations` 和 `GlobalMaterialLocalizations`，
  用于支持多语言环境

## 更新日志

新特性与破坏性变更列表请参阅
[更新日志](https://github.com/flutter/packages/blob/main/packages/material_ui/CHANGELOG.md)。

## 文档与资源

- [Material Design 3 规范](https://m3.material.io/)
- [Flutter Material 组件目录](https://docs.flutter.dev/ui/widgets/material)
- [API 参考文档](https://pub.dev/documentation/material_ui/latest/)
- [问题跟踪器](https://github.com/flutter/flutter/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22p%3A%20material_ui%22)
