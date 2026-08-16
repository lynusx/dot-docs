---
title: NetworkImage
slug: NetworkImage-class
---

从网络获取给定 URL 对应的图片，并将其与给定的缩放比例关联。

无论服务器返回的缓存请求头如何，该图片都会被缓存。

通常，此类解析出的图片流最终会生成 [dart:ui.Image]。在 Web 平台上，可以使用 [webHtmlElementStrategy] 参数使该图片流最终改为生成 [WebImageInfo]，从而使 [Image.network] 将该图片作为平台视图中的 HTML 元素来显示。此功能默认处于关闭状态（[WebHtmlElementStrategy.never]）。更多说明请参阅 [Image.network]。

另请参阅：

- [Image.network]，是由 [NetworkImage] 支持的 [Image] 组件的简写形式。
- [ImageProvider] 中的示例，展示了此类的一个自定义变体，采用了不同的图片获取逻辑。

## 构造函数

### new

```dart
const NetworkImage(
  String url, {
  double scale,
  Map<String, String>? headers,
  WebHtmlElementStrategy webHtmlElementStrategy,
})
```

创建一个对象，用于获取给定 URL 处的图片。

[scale] 参数是绘制此图片时用于达到预期尺寸的线性缩放因子。更多信息请参阅 [ImageInfo.scale]。

[webHtmlElementStrategy] 选项的默认值为 [WebHtmlElementStrategy.never]。

## 实例属性

### headers

no setter
使用 [HttpClient.get] 从网络获取图片时所用的 HTTP 请求头。

在 Web 平台上运行 Flutter 时，不会使用这些请求头。

### scale

no setter
该图片 [ImageInfo] 对象中使用的缩放比例。

### url

no setter
用于获取该图片的 URL。

### webHtmlElementStrategy

no setter
在 Web 平台上，指定何时将图片以 [WebImageInfo] 的形式加载，这会使 [Image.network] 将该图片显示在平台视图中的 HTML 元素里。

更多说明请参阅 [Image.network]。

默认值为 [WebHtmlElementStrategy.never]。

在其他平台上不起作用，其他平台始终获取字节数据。
