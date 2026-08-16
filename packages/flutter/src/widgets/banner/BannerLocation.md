---
title: BannerLocation
slug: BannerLocation-enum
---

在何处显示 [Banner]。

start 和 end 位置是相对于周边环境的 [Directionality] 而言的（可通过 [Banner.layoutDirection] 覆盖）。

## 枚举值

### topStart

当周边环境的 [Directionality]（或 [Banner.layoutDirection]）为 [TextDirection.rtl] 时，在右上角显示该横幅；当其为 [TextDirection.ltr] 时，在左上角显示。

### topEnd

当周边环境的 [Directionality]（或 [Banner.layoutDirection]）为 [TextDirection.rtl] 时，在左上角显示该横幅；当其为 [TextDirection.ltr] 时，在右上角显示。

### bottomStart

当周边环境的 [Directionality]（或 [Banner.layoutDirection]）为 [TextDirection.rtl] 时，在右下角显示该横幅；当其为 [TextDirection.ltr] 时，在左下角显示。

### bottomEnd

当周边环境的 [Directionality]（或 [Banner.layoutDirection]）为 [TextDirection.rtl] 时，在左下角显示该横幅；当其为 [TextDirection.ltr] 时，在右下角显示。
