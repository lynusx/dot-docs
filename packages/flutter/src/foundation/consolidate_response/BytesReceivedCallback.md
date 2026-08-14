---
title: BytesReceivedCallback
slug: BytesReceivedCallback-typedef
---

```dart
typedef BytesReceivedCallback = void Function(int cumulative, int? total)
```

回调函数的签名，用于在将 [HttpClientResponse] 的字节合并（consolidate）为 [Uint8List] 的过程中，每接收到一批字节时得到通知。

`cumulative` 参数包含目前为止已接收到的字节总数。如果响应经过了 gzip 压缩，该数字表示的是*通过网络*已接收到的压缩字节数。

`total` 参数包含*预期*要通过网络接收的字节总数（从 HTTP 响应头 `Content-Length` 的值中提取），如果响应体的大小无法提前得知，则为 null（这在 HTTP 分块传输编码中很常见，而分块传输编码本身在向客户端返回大量数据、且响应总大小要到请求处理完成后才能确定时也很常见）。

此类型用于 [consolidateHttpClientResponseBytes]。
