---
title: ScriptCategory
slug: ScriptCategory-enum
---

对 [TextTheme] 字形的一种特征归类，用于为 [ThemeData.textTheme] 定义其本地化的 [TextStyle] 几何属性。

针对 [Typography.geometryThemeFor] 方法，脚本类别（script category）根据 <https://material.io/go/design-typography> 中定义的三种语言类别来定义 [TextTheme] 的整体几何属性。

一般来说，`ScriptCategory.tall` 和 `ScriptCategory.dense` 脚本（针对小于标题样式的文本样式）的字体大小，比 `ScriptCategory.englishLike` 脚本大一个单位。

## 枚举值

### englishLike

西欧、中欧和东欧、以及非洲大部分地区的语言通常以拉丁字母书写。越南语是一个明显的例外：虽然它使用的是本地化形式的拉丁书写系统，但其带重音符号的字形可能比西欧语言中的字形高得多。希腊语和西里尔语的书写系统与拉丁语非常相似。

### dense

需要额外行高以容纳较大字形的语言脚本，包括中文、日文和韩文。

### tall

需要额外行高以容纳较大字形的语言脚本，包括南亚和东南亚语言、以及中东语言，如阿拉伯语、印地语、泰卢固语、泰语和越南语。
