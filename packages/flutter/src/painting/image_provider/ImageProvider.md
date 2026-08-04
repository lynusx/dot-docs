---
title: ImageProvider
slug: ImageProvider-class
---

Identifies an image without committing to the precise final asset. This allows a set of images to be identified and for the precise image to later be resolved based on the environment, e.g. the device pixel ratio.

To obtain an [ImageStream] from an [ImageProvider], call [resolve], passing it an [ImageConfiguration] object.

[ImageProvider] uses the global [imageCache] to cache images.

The type argument `T` is the type of the object used to represent a resolved configuration. This is also the type used for the key in the image cache. It should be immutable and implement the [==] operator and the [hashCode] getter. Subclasses should subclass a variant of [ImageProvider] with an explicit `T` type argument.

The type argument does not have to be specified when using the type as an argument (where any image provider is acceptable).

The following image formats are supported: {@macro dart.ui.imageFormats}

## Lifecycle of resolving an image

The [ImageProvider] goes through the following lifecycle to resolve an image, once the [resolve] method is called:

1. Create an [ImageStream] using [createStream] to return to the caller. This stream will be used to communicate back to the caller when the image is decoded and ready to display, or when an error occurs. 2. Obtain the key for the image using [obtainKey]. Calling this method can throw exceptions into the zone asynchronously or into the call stack synchronously. To handle that, an error handler is created that catches both synchronous and asynchronous errors, to make sure errors can be routed to the correct consumers. The error handler is passed on to [resolveStreamForKey] and the [ImageCache]. 3. If the key is successfully obtained, schedule resolution of the image using that key. This is handled by [resolveStreamForKey]. That method may fizzle if it determines the image is no longer necessary, use the provided [ImageErrorListener] to report an error, set the completer from the cache if possible, or call [loadImage] to fetch the encoded image bytes and schedule decoding. 4. The [loadImage] method is responsible for both fetching the encoded bytes and decoding them using the provided [ImageDecoderCallback]. It is called in a context that uses the [ImageErrorListener] to report errors back.

Subclasses normally only have to implement the [loadImage] and [obtainKey] methods. A subclass that needs finer grained control over the [ImageStream] type must override [createStream]. A subclass that needs finer grained control over the resolution, such as delaying calling [loadImage], must override [resolveStreamForKey].

The [resolve] method is marked as [nonVirtual] so that [ImageProvider]s can be properly composed, and so that the base class can properly set up error handling for subsequent methods.

## Using an [ImageProvider]

{@tool snippet}

The following shows the code required to write a widget that fully conforms to the [ImageProvider] and [Widget] protocols. (It is essentially a bare-bones version of the [Image] widget.)

```dart
class MyImage extends StatefulWidget {
  const MyImage({
    super.key,
    required this.imageProvider,
  });

  final ImageProvider imageProvider;

  @override
  State<MyImage> createState() => _MyImageState();
}

class _MyImageState extends State<MyImage> {
  ImageStream? _imageStream;
  ImageInfo? _imageInfo;

  @override
  void didChangeDependencies() {
    super.didChangeDependencies();
    // We call _getImage here because createLocalImageConfiguration() needs to
    // be called again if the dependencies changed, in case the changes relate
    // to the DefaultAssetBundle, MediaQuery, etc, which that method uses.
    _getImage();
  }

  @override
  void didUpdateWidget(MyImage oldWidget) {
    super.didUpdateWidget(oldWidget);
    if (widget.imageProvider != oldWidget.imageProvider) {
      _getImage();
    }
  }

  void _getImage() {
    final ImageStream? oldImageStream = _imageStream;
    _imageStream = widget.imageProvider.resolve(createLocalImageConfiguration(context));
    if (_imageStream!.key != oldImageStream?.key) {
      // If the keys are the same, then we got the same image back, and so we don't
      // need to update the listeners. If the key changed, though, we must make sure
      // to switch our listeners to the new image stream.
      final ImageStreamListener listener = ImageStreamListener(_updateImage);
      oldImageStream?.removeListener(listener);
      _imageStream!.addListener(listener);
    }
  }

  void _updateImage(ImageInfo imageInfo, bool synchronousCall) {
    setState(() {
      // Trigger a build whenever the image changes.
      _imageInfo?.dispose();
      _imageInfo = imageInfo;
    });
  }

  @override
  void dispose() {
    _imageStream?.removeListener(ImageStreamListener(_updateImage));
    _imageInfo?.dispose();
    _imageInfo = null;
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return RawImage(
      image: _imageInfo?.image, // this is a dart:ui Image object
      scale: _imageInfo?.scale ?? 1.0,
    );
  }
}
```
{@end-tool}

## Creating an [ImageProvider]

{@tool sample}
In this example, a variant of [NetworkImage] is created that passes all the [ImageConfiguration] information (locale, platform, size, etc) to the server using query arguments in the image URL.

** See code in examples/api/lib/painting/image_provider/image_provider.0.dart **
{@end-tool}

## 构造函数

### new

```dart
const ImageProvider()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例方法

### createStream

```dart
ImageStream createStream(ImageConfiguration configuration)
```

Called by [resolve] to create the [ImageStream] it returns.

Subclasses should override this instead of [resolve] if they need to return some subclass of [ImageStream]. The stream created here will be passed to [resolveStreamForKey].

### evict

```dart
Future<bool> evict({
  ImageCache? cache,
  ImageConfiguration configuration = ImageConfiguration.empty,
})
```

Evicts an entry from the image cache.

Returns a [Future] which indicates whether the value was successfully removed.

The [ImageProvider] used does not need to be the same instance that was passed to an [Image] widget, but it does need to create a key which is equal to one.

The [cache] is optional and defaults to the global image cache.

The [configuration] is optional and defaults to [ImageConfiguration.empty].

{@tool snippet}

The following sample code shows how an image loaded using the [Image] widget can be evicted using a [NetworkImage] with a matching URL.

```dart
class MyWidget extends StatelessWidget {
  const MyWidget({
    super.key,
    this.url = ' ... ',
  });

  final String url;

  @override
  Widget build(BuildContext context) {
    return Image.network(url);
  }

  void evictImage() {
    final NetworkImage provider = NetworkImage(url);
    provider.evict().then<void>((bool success) {
      if (success) {
        debugPrint('removed image!');
      }
    });
  }
}
```
{@end-tool}

### loadBuffer

```dart
ImageStreamCompleter loadBuffer(T key, DecoderBufferCallback decode)
```

Converts a key into an [ImageStreamCompleter], and begins fetching the image.

This method is deprecated. Implement [loadImage] instead.

The [decode] callback provides the logic to obtain the codec for the image.

See also:

- [ResizeImage], for modifying the key to account for cache dimensions.

### loadImage

```dart
ImageStreamCompleter loadImage(T key, ImageDecoderCallback decode)
```

Converts a key into an [ImageStreamCompleter], and begins fetching the image.

For backwards-compatibility the default implementation of this method returns an object that will cause [resolveStreamForKey] to consult [loadBuffer]. However, implementors of this interface should only override this method and not [loadBuffer], which is deprecated.

The [decode] callback provides the logic to obtain the codec for the image.

See also:

- [ResizeImage], for modifying the key to account for cache dimensions.

### obtainCacheStatus

```dart
Future<ImageCacheStatus?> obtainCacheStatus({
  required ImageConfiguration configuration,
  ImageErrorListener? handleError,
})
```

Returns the cache location for the key that this [ImageProvider] creates.

The location may be [ImageCacheStatus.untracked], indicating that this image provider's key is not available in the [ImageCache].

If the `handleError` parameter is null, errors will be reported to [FlutterError.onError], and the method will return null.

A completed return value of null indicates that an error has occurred.

### obtainKey

```dart
Future<T> obtainKey(ImageConfiguration configuration)
```

Converts an [ImageProvider]'s settings plus an [ImageConfiguration] to a key that describes the precise image to load.

The type of the key is determined by the subclass. It is a value that unambiguously identifies the image (_including its scale_) that the [loadImage] method will fetch. Different [ImageProvider]s given the same constructor arguments and [ImageConfiguration] objects should return keys that are '==' to each other (possibly by using a class for the key that itself implements [==]).

If the result can be determined synchronously, this function should return a [SynchronousFuture]. This allows image resolution to progress synchronously during a frame rather than delaying image loading.

### resolve

```dart
ImageStream resolve(ImageConfiguration configuration)
```

Resolves this image provider using the given `configuration`, returning an [ImageStream].

This is the public entry-point of the [ImageProvider] class hierarchy.

Subclasses should implement [obtainKey] and [loadImage], which are used by this method. If they need to change the implementation of [ImageStream] used, they should override [createStream]. If they need to manage the actual resolution of the image, they should override [resolveStreamForKey].

See the Lifecycle documentation on [ImageProvider] for more information.

### resolveStreamForKey

```dart
void resolveStreamForKey(
  ImageConfiguration configuration,
  ImageStream stream,
  T key,
  ImageErrorListener handleError,
)
```

Called by [resolve] with the key returned by [obtainKey].

Subclasses should override this method rather than calling [obtainKey] if they need to use a key directly. The [resolve] method installs appropriate error handling guards so that errors will bubble up to the right places in the framework, and passes those guards along to this method via the [handleError] parameter.

It is safe for the implementation of this method to call [handleError] multiple times if multiple errors occur, or if an error is thrown both synchronously into the current part of the stack and thrown into the enclosing [Zone].

The default implementation uses the key to interact with the [ImageCache], calling [ImageCache.putIfAbsent] and notifying listeners of the [stream]. Implementers that do not call super are expected to correctly use the [ImageCache].

