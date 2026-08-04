---
title: CupertinoDatePickerMode
slug: CupertinoDatePickerMode-enum
---

Different display modes of [CupertinoDatePicker].

See also:

- [CupertinoDatePicker], the class that implements different display modes of the iOS-style date picker.
- [CupertinoPicker], the class that implements a content agnostic spinner UI.

## 枚举值

### time
Mode that shows the date in hour, minute, and (optional) an AM/PM designation. The AM/PM designation is shown only if [CupertinoDatePicker] does not use 24h format. Column order is subject to internationalization.

Example: ` 4 | 14 | PM `.

### date
Mode that shows the date in month, day of month, and year. Name of month is spelled in full. Column order is subject to internationalization.

Example: ` July | 13 | 2012 `.

### dateAndTime
Mode that shows the date as day of the week, month, day of month and the time in hour, minute, and (optional) an AM/PM designation. The AM/PM designation is shown only if [CupertinoDatePicker] does not use 24h format. Column order is subject to internationalization.

Example: ` Fri Jul 13 | 4 | 14 | PM `

### monthYear
Mode that shows the date in month and year. Name of month is spelled in full. Column order is subject to internationalization.

Example: ` July | 2012 `.

