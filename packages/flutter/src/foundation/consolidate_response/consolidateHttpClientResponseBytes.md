---
title: consolidateHttpClientResponseBytes
slug: consolidateHttpClientResponseBytes-function
---

```dart
Future<Uint8List> consolidateHttpClientResponseBytes(
  HttpClientResponse response, {
  bool autoUncompress = true,
  BytesReceivedCallback? onBytesReceived,
})
```

高效地将 [HttpClientResponse] 的响应体转换为 [Uint8List]。

返回的 future 会转发 `response` 发出的任何错误。

如果指定了 `onBytesReceived` 回调，则在合并响应字节的过程中，每接收到一批字节都会调用该回调。如果回调抛出错误，响应的处理会中止，返回的 future 会以回调抛出的错误结束。有关如何解读该回调参数的更多信息，请参阅 [BytesReceivedCallback] 的文档。

如果 `response` 经过了 gzip 压缩，且 `autoUncompress` 参数为 true，则此方法会自动解压返回列表中的字节（前提是尚未通过 [HttpClient.autoUncompress] 完成解压）。要从此方法获取压缩字节（假设响应发送的是压缩字节），需要同时将 [HttpClient.autoUncompress] 和 `autoUncompress` 参数都设置为 false。
