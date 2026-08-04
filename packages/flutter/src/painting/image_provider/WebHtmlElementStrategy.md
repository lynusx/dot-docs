---
title: WebHtmlElementStrategy
slug: WebHtmlElementStrategy-enum
---

The strategy for [Image.network] and [NetworkImage] to decide whether to display images in HTML elements contained in a platform view instead of fetching bytes.

See [Image.network] for more explanation on the impact.

This option is only effective on the Web platform. Other platforms always display network images by fetching bytes.

## 枚举值

### never
Only show images by fetching bytes, and report errors if the fetch encounters errors.

### fallback
Prefer fetching bytes to display images, and fall back to HTML elements when fetching bytes is not available.

This strategy uses HTML elements only if `headers` is empty and the fetch encounters errors. Errors may still be reported if neither approach works.

### prefer
Prefer HTML elements to display images, and fall back to fetching bytes when HTML elements do not work.

This strategy fetches bytes only if `headers` is not empty, since HTML elements do not support headers. Errors may still be reported if neither approach works.

