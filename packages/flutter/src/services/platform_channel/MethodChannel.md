---
title: MethodChannel
slug: MethodChannel-class
---

一个具名通道，使用异步方法调用与平台插件通信。

方法调用在发送前会被编码为二进制形式，接收到的二进制结果则会被解码为 Dart 值。所使用的 [MethodCodec] 必须与平台插件所使用的编解码器兼容，这可以通过在平台端为此通道创建一个对应的 method channel 来实现。参数和结果的 Dart 类型是 `dynamic`，但只能使用指定 [MethodCodec] 所支持的值。使用不受支持的值应被视为编程错误，并会导致抛出异常。所有编解码器都支持 null 值。

通道的逻辑身份由其名称决定。同名的通道会相互干扰彼此的通信。

{@template flutter.services.method_channel.FIFO}
Flutter 框架提供的所有 [MethodChannel] 都保证 FIFO（先进先出）顺序。应用程序可以认为，通过内置 [MethodChannel] 发送的方法调用，平台插件接收到的顺序与发送顺序一致。
{@endtemplate}

参见：<https://flutter.dev/to/platform-channels/>

## 构造函数

### new

```dart
const MethodChannel(
  String name, [
  MethodCodec codec = const StandardMethodCodec(),
  BinaryMessenger? binaryMessenger,
])
```

创建一个具有指定 [name] 的 [MethodChannel]。

除非另有指定，否则所使用的 [codec] 将为 [StandardMethodCodec]。

如果 [binaryMessenger] 为 null，则使用默认的 [ServicesBinding.defaultBinaryMessenger] 实例。

## 实例属性

### binaryMessenger

无设置器
为此通道发送字节数据的信使（messenger）。

在根 Isolate 或 Web 上，默认使用 [ServicesBinding.defaultBinaryMessenger]。在其他上下文中，默认值是来自 [BackgroundIsolateBinaryMessenger.ensureInitialized] 的一个 [BackgroundIsolateBinaryMessenger]。

### codec

此通道所使用的消息编解码器，不能为 null。

### name

进行通信所依据的逻辑通道，不能为 null。

## 实例方法

### invokeListMethod

```dart
Future<List<T>?> invokeListMethod(
  String method, [
  dynamic arguments,
])
```

[invokeMethod] 的一种实现，可以返回带类型的列表。

Dart 泛型是具体化（reified）的，这意味着一个无类型的 `List<dynamic>` 不能伪装成 `List<T>`。由于 [invokeMethod] 只能返回 `dynamic` 类型的列表，因此我们改为使用 [List.cast] 创建一个新的带类型列表。

另请参阅：

- [invokeMethod]，此调用委托给它执行。

### invokeMapMethod

```dart
Future<Map<K, V>?> invokeMapMethod(
  String method, [
  dynamic arguments,
])
```

[invokeMethod] 的一种实现，可以返回带类型的映射。

Dart 泛型是具体化（reified）的，这意味着一个无类型的 `Map<dynamic, dynamic>` 不能伪装成 `Map<K, V>`。由于 [invokeMethod] 只能返回 `dynamic` 类型的映射，因此我们改为使用 [Map.cast] 创建一个新的带类型映射。

另请参阅：

- [invokeMethod]，此调用委托给它执行。

### invokeMethod

```dart
Future<T?> invokeMethod(String method, [dynamic arguments])
```

在此通道上以指定的 [arguments] 调用某个 [method]。

[arguments] 的静态类型是 `dynamic`，但只能使用此通道的 [codec] 所支持的值。返回结果同样如此。默认编解码器所支持的值，以及它们在各平台上对应的表示方式，记录在 [StandardMessageCodec] 中。

该方法的泛型参数 `T` 可以由周围的上下文推断得出，也可以显式提供。如果它与该通道返回的实际类型不匹配，将在运行时抛出 [TypeError]。`T` 不能是带有除 `dynamic` 之外泛型参数的类。例如，不支持 `Map<String, String>`，但支持 `Map<dynamic, dynamic>` 或 `Map`。

返回一个 [Future]，其结果为以下之一：

- 一个结果（可能为 null），表示调用成功；
- 一个 [PlatformException]，表示调用在平台插件中失败；
- 一个 [MissingPluginException]，表示该方法尚未被任何平台插件实现。

以下代码片段演示了如何在 Dart 中使用 MethodChannel 调用平台方法，以及如何在 Java（针对 Android）和 Objective-C（针对 iOS）中实现这些方法。

{@tool snippet}

这段代码可能会被打包成一个音乐插件，参见 <https://flutter.dev/to/develop-packages>：

```dart
abstract final class Music {
  static const MethodChannel _channel = MethodChannel('music');

  static Future<bool> isLicensed() async {
    // invokeMethod 返回一个 Future<T?>，因此我们通过将返回值为 null 的
    // 情况视为 false 来处理该情况。
    return _channel.invokeMethod<bool>('isLicensed').then<bool>((bool? value) => value ?? false);
  }

  static Future<List<Song>> songs() async {
    // 这里的 invokeMethod 返回一个 Future<dynamic>，其结果是一个
    // List<dynamic>，其中元素为 Map<dynamic, dynamic>。因此，即使
    // 涉及的实际值能够支持诸如 List<Map<String, String>> 这样的带类型
    // 容器，后续处理代码也不能假定其类型如此。
    // 无论 `T` 取何值，都无法推断出正确的类型。
    final List<dynamic>? songs = await _channel.invokeMethod<List<dynamic>>('getSongs');
    return songs?.cast<Map<String, Object?>>().map<Song>(Song.fromJson).toList() ?? <Song>[];
  }

  static Future<void> play(Song song, double volume) async {
    // 平台端发生的错误会导致 invokeMethod 抛出 PlatformException。
    try {
      return await _channel.invokeMethod('play', <String, dynamic>{
        'song': song.id,
        'volume': volume,
      });
    } on PlatformException catch (e) {
      throw ArgumentError('Unable to play ${song.title}: ${e.message}');
    }
  }
}

class Song {
  Song(this.id, this.title, this.artist);

  final String id;
  final String title;
  final String artist;

  static Song fromJson(Map<String, Object?> json) {
    return Song(json['id']! as String, json['title']! as String, json['artist']! as String);
  }
}
```

{@end-tool}

{@tool snippet}

Java（针对 Android）：

```java
// Assumes existence of an Android MusicApi.
public class MusicPlugin implements MethodCallHandler {
  @Override
  public void onMethodCall(MethodCall call, Result result) {
    switch (call.method) {
      case "isLicensed":
        result.success(MusicApi.checkLicense());
        break;
      case "getSongs":
        final List<MusicApi.Track> tracks = MusicApi.getTracks();
        final List<Object> json = ArrayList<>(tracks.size());
        for (MusicApi.Track track : tracks) {
          json.add(track.toJson()); // Map<String, Object> entries
        }
        result.success(json);
        break;
      case "play":
        final String song = call.argument("song");
        final double volume = call.argument("volume");
        try {
          MusicApi.playSongAtVolume(song, volume);
          result.success(null);
        } catch (MusicalException e) {
          result.error("playError", e.getMessage(), null);
        }
        break;
      default:
        result.notImplemented();
    }
  }
  // Other methods elided.
}
```

{@end-tool}

{@tool snippet}

Objective-C（针对 iOS）：

```objectivec
@interface MusicPlugin : NSObject<FlutterPlugin>
@end

// Assumes existence of an iOS Broadway Play Api.
@implementation MusicPlugin
- (void)handleMethodCall:(FlutterMethodCall*)call result:(FlutterResult)result {
  if ([@"isLicensed" isEqualToString:call.method]) {
    result([NSNumber numberWithBool:[BWPlayApi isLicensed]]);
  } else if ([@"getSongs" isEqualToString:call.method]) {
    NSArray* items = [BWPlayApi items];
    NSMutableArray* json = [NSMutableArray arrayWithCapacity:items.count];
    for (final BWPlayItem* item in items) {
      [json addObject:@{ @"id":item.itemId, @"title":item.name, @"artist":item.artist }];
    }
    result(json);
  } else if ([@"play" isEqualToString:call.method]) {
    NSString* itemId = call.arguments[@"song"];
    NSNumber* volume = call.arguments[@"volume"];
    NSError* error = nil;
    BOOL success = [BWPlayApi playItem:itemId volume:volume.doubleValue error:&error];
    if (success) {
      result(nil);
    } else {
      result([FlutterError errorWithCode:[NSString stringWithFormat:@"Error %ld", error.code]
                                 message:error.domain
                                 details:error.localizedDescription]);
    }
  } else {
    result(FlutterMethodNotImplemented);
  }
}
// Other methods elided.
@end
```

{@end-tool}

另请参阅：

- [invokeListMethod]，用于自动返回带类型的列表。
- [invokeMapMethod]，用于自动返回带类型的映射。
- [StandardMessageCodec]，它定义了 [StandardMethodCodec] 所支持的负载（payload）值。
- [JSONMessageCodec]，它定义了 [JSONMethodCodec] 所支持的负载值。
- <https://api.flutter.dev/javadoc/io/flutter/plugin/common/MethodCall.html>，了解如何在 Android 上访问方法调用的参数。

### setMethodCallHandler

```dart
void setMethodCallHandler(
  Future<dynamic> Function(MethodCall call)? handler,
)
```

为在此通道上接收方法调用设置一个回调。

给定的回调将替换此通道当前已注册的回调（如果有的话）。若要移除处理器，请将 `handler` 参数传入 null。

如果处理器返回的 future 以某个结果完成，该值会按此通道的 [codec] 所定义的格式，包装在一个成功信封（success envelope）中发送回平台插件调用方。如果该 future 以一个 [PlatformException] 完成，则会使用该异常的字段来填充一个错误信封并将其发送回去。如果该 future 以一个 [MissingPluginException] 完成，则会发送一个空回复，效果与未设置方法调用处理器时相同。任何其他异常都会导致发送一个错误信封。
