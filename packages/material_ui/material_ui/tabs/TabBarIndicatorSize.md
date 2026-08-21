---
title: TabBarIndicatorSize
slug: TabBarIndicatorSize-enum
---

定义如何计算选中标签指示器的边界。

另请参阅：

- [TabBar]，用于显示一行标签。
- [TabBarView]，用于为当前选中的标签显示对应的组件。
- [TabBar.indicator]，用于定义选中标签指示器相对于标签边界的外观。

## 枚举值

### tab

标签指示器的边界与该标签在标签栏中所占的空间同宽：从上一个标签的右边缘到下一个标签的左边缘。

### label

标签的边界仅与（居中的）标签组件本身同宽。

此取值用于将标签的标签内容（通常是 [Tab] 组件的文本或图标）与选中标签指示器对齐。
