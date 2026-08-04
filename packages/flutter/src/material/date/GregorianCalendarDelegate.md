---
title: GregorianCalendarDelegate
slug: GregorianCalendarDelegate-class
---

A [CalendarDelegate] implementation for the Gregorian calendar system.

The Gregorian calendar is the most widely used civil calendar worldwide. This delegate provides standard date interpretation, formatting, and navigation based on the Gregorian system.

This delegate is the default calendar system for [CalendarDatePicker].

See also:
- [CalendarDelegate], the base class for defining custom calendars.
- [CalendarDatePicker], which uses this delegate for date selection.

## 构造函数

### new

```dart
const GregorianCalendarDelegate()
```

Creates a calendar delegate that uses the Gregorian calendar and the conventions of the current [MaterialLocalizations].

## 实例方法

### getDaysInMonth

```dart
int getDaysInMonth(int year, int month)
```

override
{@macro flutter.material.date.getDaysInMonth}

