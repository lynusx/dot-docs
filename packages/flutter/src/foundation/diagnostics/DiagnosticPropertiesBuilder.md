---
title: DiagnosticPropertiesBuilder
slug: DiagnosticPropertiesBuilder-class
---

用于累积属性和配置的构建器，以便根据 [Diagnosticable] 对象组装出 [DiagnosticsNode]。

## 构造函数

### new

```dart
DiagnosticPropertiesBuilder()
```

创建一个 [DiagnosticPropertiesBuilder]，其 [properties] 初始化为一个空数组。

### fromProperties

```dart
DiagnosticPropertiesBuilder.fromProperties(List<DiagnosticsNode> properties)
```

使用给定的 [properties] 创建一个 [DiagnosticPropertiesBuilder]。

## 实例属性

### defaultDiagnosticsTreeStyle

若未指定样式，[DiagnosticsNode] 使用的默认样式。

### emptyBodyDescription

若节点没有可显示的属性或子节点，用于展示的描述文字。

### properties

目前已累积的属性列表。

## 实例方法

### add

```dart
void add(DiagnosticsNode property)
```

向属性列表中添加一个属性。
