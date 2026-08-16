---
title: StandardComponentType
slug: StandardComponentType-enum
---

用于标识标准 UI 组件的枚举。

此枚举用于为组件附加一个 key，将其标识为标准 UI 组件，以便进行测试和发现。

测试基础设施（例如 Flutter 测试框架中的 `find` 对象）使用它来准确识别和／或激活代表标准 UI 组件的特定组件，因为其中许多组件在使用的图标或工具提示上略有差异，为它们编写有效的测试匹配器既脆弱又容易出错。

这些 key 对 UI 元素的功能没有任何影响，仅仅是一种标识手段。除了能被测试基础设施找到之外，带有此 key 的组件不会被特殊对待。如果测试不会去查找它们，那么为组件添加这些 key 就没有任何意义。

任何应用了此处某个值对应 [key] 的组件，在测试中都会被视为该类型的标准 UI 组件。

这里收录的类型通常仅限于那些难以或很难为其创建可靠测试匹配器的组件。它不是（也不应该成为）标准 UI 组件的详尽列表。

另请参阅：

- [CommonFinders.backButton]，在测试中以 `find.backButton()` 的形式使用。
- [CommonFinders.closeButton]，在测试中以 `find.closeButton()` 的形式使用。

## 枚举值

### backButton

表示关联的组件是一个标准返回按钮，通常用于导航回上一个界面。

### closeButton

表示关联的组件是一个关闭按钮，通常用于关闭对话框或模态表单。

### moreButton

表示关联的组件是一个“更多”按钮，通常用于显示附加选项菜单。

### drawerButton

表示关联的组件是一个抽屉按钮，通常用于打开抽屉。

## 实例属性

### key

无 setter
返回该 [StandardComponentType] 对应的 [ValueKey]。

将此 key 附加到组件上，以表明它是一个标准 UI 组件。
