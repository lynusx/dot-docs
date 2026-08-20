---
title: CupertinoUiCompatibilityBridge
slug: CupertinoUiCompatibilityBridge-class
---

A bridge widget for applications that have migrated to `package:cupertino_ui` but still contain subtrees or package dependencies using `package:flutter/cupertino.dart`.

This widget maps the parent [modern.CupertinoThemeData] from `package:cupertino_ui` into a legacy [legacy.CupertinoThemeData] and overrides [legacy.Localizations] with delegates so that legacy widgets in [child] can resolve `legacy.CupertinoTheme.of(context)` and `legacy.CupertinoLocalizations.of(context)`.

## App-wide usage

The recommended way to use this bridge across an entire application is to wrap the app once using [modern.CupertinoApp.builder]:

```dart
import 'package:cupertino_ui/cupertino_ui.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return CupertinoApp(
      theme: const CupertinoThemeData(
        primaryColor: CupertinoColors.systemIndigo,
      ),
      builder: (BuildContext context, Widget? child) {
        return CupertinoUiCompatibilityBridge(child: child!);
      },
      home: const HomeScreen(),
    );
  }
}
```

## Subtree usage

Alternatively, wrap specific legacy package widgets or subtrees:

```dart
import 'package:cupertino_ui/cupertino_ui.dart';
import 'package:some_legacy_package/some_legacy_package.dart';

class MyScreen extends StatelessWidget {
  const MyScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return CupertinoPageScaffold(
      navigationBar: const CupertinoNavigationBar(
        middle: Text('Migrated Screen'),
      ),
      child: CupertinoUiCompatibilityBridge(
        child: LegacyPackageWidget(),
      ),
    );
  }
}
```

## 构造函数

### new

```dart
const CupertinoUiCompatibilityBridge({
  super.key,
  required Widget child,
  List<LocalizationsDelegate<dynamic>>? delegates,
})
```

Creates a [CupertinoUiCompatibilityBridge].

## 实例属性

### child

The widget below this widget in the tree.

### delegates

The localizations delegates for legacy widgets.

Defaults to `[GlobalCupertinoLocalizations.delegate, GlobalWidgetsLocalizations.delegate]`.
