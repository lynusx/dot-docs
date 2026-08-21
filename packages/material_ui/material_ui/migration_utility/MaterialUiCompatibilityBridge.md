---
title: MaterialUiCompatibilityBridge
slug: MaterialUiCompatibilityBridge-class
---

一个桥接组件，供已经迁移到 `package:material_ui`、但仍包含使用 `package:flutter/material.dart` 的子树或包依赖的应用使用。

此组件将来自 `package:material_ui` 的父级 [modern.ThemeData] 映射为一个旧版的 [legacy.ThemeData]，并使用委托覆盖 [legacy.Localizations]，使 [child] 中的旧版组件能够解析 `legacy.Theme.of(context)` 和 `legacy.MaterialLocalizations.of(context)`。

## 全应用范围的用法

在整个应用中使用此桥接组件的推荐方式，是通过 [modern.MaterialApp.builder] 对应用整体进行一次包装：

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
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: const Color(0xFF6750A4)),
      ),
      builder: (BuildContext context, Widget? child) {
        return MaterialUiCompatibilityBridge(child: child!);
      },
      home: const HomeScreen(),
    );
  }
}
```

## 子树范围的用法

也可以只包装特定的旧版包组件或子树：

```dart
import 'package:material_ui/material_ui.dart';
import 'package:some_legacy_package/some_legacy_package.dart';

class MyScreen extends StatelessWidget {
  const MyScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Migrated Screen')),
      body: MaterialUiCompatibilityBridge(
        child: LegacyPackageWidget(),
      ),
    );
  }
}
```

## 构造函数

### new

```dart
const MaterialUiCompatibilityBridge({
  super.key,
  required Widget child,
  List<LocalizationsDelegate<dynamic>>? delegates,
})
```

创建一个 [MaterialUiCompatibilityBridge]。

## 实例属性

### child

此组件在组件树中下方的子组件。

### delegates

旧版组件使用的本地化委托。

默认值为 `[GlobalCupertinoLocalizations.delegate, GlobalMaterialLocalizations.delegate, GlobalWidgetsLocalizations.delegate]`。
