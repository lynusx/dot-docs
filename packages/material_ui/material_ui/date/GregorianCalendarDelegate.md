---
title: GregorianCalendarDelegate
slug: GregorianCalendarDelegate-class
---

针对公历系统的 [CalendarDelegate] 实现。

公历是全球使用最广泛的民用历法。此委托基于公历系统提供标准的日期解析、格式化和导航功能。

此委托是 [CalendarDatePicker] 的默认日历系统。

另请参阅：

- [CalendarDelegate]，用于定义自定义日历的基类。
- [CalendarDatePicker]，使用此委托进行日期选择。

## 构造函数

### new

```dart
const GregorianCalendarDelegate()
```

创建一个使用公历、并遵循当前 [MaterialLocalizations] 约定的日历委托。

## 实例方法

### getDaysInMonth

```dart
int getDaysInMonth(int year, int month)
```

override
{@macro material_ui.date.getDaysInMonth}
