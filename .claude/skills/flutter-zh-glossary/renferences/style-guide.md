# Flutter / Dart 中文翻译风格指南

## 风格要求

- 使用简体中文。
- 技术文档风格：准确、简洁、不口语化。
- 被动语态转为主动语态（见下方句式转换表）。
- **中文与英文单词、数字之间加空格**：如"使用 Flutter 开发应用"、"共 3 个参数"、"性能提升 20%"。这是中文技术文档最基本、也最容易被忽略的排版规范。行内代码、加粗等 Markdown 格式包裹的英文词（如 `` `setState` ``、**Widget**）可以不额外加空格，格式本身已提供视觉分隔，但纯文字里裸露的英文单词/数字必须加空格，不能写成"使用Flutter开发"。
- **中文语境下用全角标点**（，。、：；！？），英文半角逗号、句号、分号只保留在代码块/行内代码内部，不要带进中文叙述句子里。
- 数字统一用阿拉伯数字（"3 个参数"而不是"三个参数"），列表编号除外。
- 英文括号内的补充说明保留，必要时把英文括号改成中文括号。
- 保持 Flutter 常见描述方式的地道译法：
  - "This widget..." → "此组件..." 或 "该 Widget..."
  - "This class..." → "此类..."
  - "This method..." → "此方法..."

## 避免翻译腔

除了被动转主动，这几个是英译中最常见的翻译腔来源：

- **少用"对……进行……"这类绕口的过度正式结构**：如"对该方法进行调用"→"调用该方法"；"对配置进行更新"→"更新配置"。
- **长句按中文习惯拆成短句**，不必逐字保留英文原句的从句结构——一个英文长句翻成两三个中文短句是常见且推荐的做法，比强行塞进一个长句里更自然。
- **避免"的"字过度堆叠**：像"一个用于创建具有复杂交互功能的用户界面的组件"这种多层定语，拆成"一个组件，用于创建具有复杂交互功能的用户界面"会更顺。

## 常见句式转换（被动转主动）

逐字直译英文的被动语态在中文里很别扭，翻译时按下表的思路转换：

| 英文原文                             | 不推荐（直译）             | 推荐                   |
| ------------------------------------ | -------------------------- | ---------------------- |
| This widget is used to...            | 此组件被用于...            | 此组件用于...          |
| Returns the value...                 | 该值被返回                 | 返回该值               |
| It is recommended to...              | 建议被采取...              | 建议...                |
| The default value is...              | 默认值是被设置为...        | 默认值为...            |
| Throws an error if...                | 一个错误会被抛出，如果...  | 如果...，则抛出错误    |
| This method returns...               | 该方法被返回...            | 此方法返回...          |
| The result is cached.                | 结果被缓存                 | 结果会被缓存           |
| Can be used to...                    | 可以被用来...              | 可用于...              |
| Call the method to update the state. | 对该方法进行调用以更新状态 | 调用该方法即可更新状态 |

## 完整翻译示例

### 示例 1：类文档注释（含 DartDoc 模板标记与方括号引用）

原文：

```dart
/// {@template widgets.container}
/// A convenience widget that combines common painting, positioning, and sizing widgets.
///
/// See also:
///
///  * [Align], which moves its child around within itself.
/// {@endtemplate}
```

译文：

```dart
/// {@template widgets.container}
/// 一个便捷的组件，整合了常用的绘制、定位和尺寸调整组件。
///
/// 另请参阅：
///
///  * [Align]，可在自身范围内移动其子组件。
/// {@endtemplate}
```

`{@template}`/`{@endtemplate}` 整段不翻译；`[Align]` 方括号引用原样保留，后面的说明文字正常翻译。

### 示例 2：Markdown 链接与代码注释

原文：
For more information, see [BuildContext](BuildContext.md).

```dart
// This is a simple example of using the widget.
Widget build(BuildContext context) {
  return Container(); // Returns an empty container.
}
```

译文：
有关更多信息，请参阅 [BuildContext](BuildContext.md)（构建上下文）。

```dart
// 这是使用该组件的一个简单示例。
Widget build(BuildContext context) {
  return Container(); // 返回一个空容器。
}
```

链接可见文字"see"译成"请参阅"，`BuildContext` 保持英文，链接目标 `BuildContext.md` 不变；代码里的两条 `//` 注释被译成中文，标识符（`Widget`、`BuildContext`、`Container`）原样不动。

### 示例 3：枚举与参数说明

原文：The [MainAxisAlignment] enum controls how the [Row] and [Column] place their children along the main axis. The default is [MainAxisAlignment.start].

译文：[MainAxisAlignment]（主轴对齐）枚举控制 [Row]（行）和 [Column]（列）如何沿主轴放置其子组件。默认值为 [MainAxisAlignment.start]。

四个方括号引用全部原样保留；`MainAxisAlignment`、`Row`、`Column` 首次出现按【双】加中文注解，而 `MainAxisAlignment.start` 是具体的枚举取值（代码上下文），不做任何翻译或标注。

### 示例 4：带 Front Matter 元数据的文档开头

原文：

```markdown
---
title: Introduction to widgets
description: Learn the basics of Flutter's widget system.
slug: /ui/widgets-intro
sidebar_position: 2
---

# Introduction to widgets

Flutter widgets are built using a modern framework...
```

译文：

```markdown
---
title: Introduction to widgets
description: Learn the basics of Flutter's widget system.
slug: /ui/widgets-intro
sidebar_position: 2
---

# 组件简介

Flutter 组件基于一套现代化框架构建而成……
```

`---` 之间的 Front Matter 整块不动，`title`、`slug` 等键和值都保持英文原样；从 `# Introduction to widgets` 开始才是正文，正常翻译。
