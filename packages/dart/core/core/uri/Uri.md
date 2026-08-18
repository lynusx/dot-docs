---
title: Uri
slug: Uri-class
---

一个已解析的 URI，例如 URL。

要使用特定的组成部分创建 URI，请使用 [Uri.new]：

```dart
var httpsUri = Uri(
    scheme: 'https',
    host: 'dart.dev',
    path: 'language/built-in-types',
    fragment: 'numbers');
print(httpsUri); // https://dart.dev/language/built-in-types#numbers

httpsUri = Uri(
    scheme: 'https',
    host: 'example.com',
    path: '/page/',
    queryParameters: {'search': 'blue', 'limit': '10'});
print(httpsUri); // https://example.com/page/?search=blue&limit=10

final mailtoUri = Uri(
    scheme: 'mailto',
    path: 'John.Doe@example.com',
    queryParameters: {'subject': 'Example'});
print(mailtoUri); // mailto:John.Doe@example.com?subject=Example
```

## HTTP 与 HTTPS URI

要创建方案为 https 的 URI，请使用 [Uri.https] 或 [Uri.http]：

```dart
final httpsUri = Uri.https('example.com', 'api/fetch', {'limit': '10'});
print(httpsUri); // https://example.com/api/fetch?limit=10
```

## File URI

要根据文件路径创建 URI，请使用 [Uri.file]：

```dart
final fileUriUnix =
    Uri.file(r'/home/myself/images/image.png', windows: false);
print(fileUriUnix); // file:///home/myself/images/image.png

final fileUriWindows =
    Uri.file(r'C:\Users\myself\Documents\image.png', windows: true);
print(fileUriWindows); // file:///C:/Users/myself/Documents/image.png
```

如果该 URI 不是 file URI，调用此方法会抛出 [UnsupportedError]。

## Directory URI

与 [Uri.file] 类似，区别在于非空的 URI 路径会以斜杠结尾。

```dart
final fileDirectory =
    Uri.directory('/home/myself/data/image', windows: false);
print(fileDirectory); // file:///home/myself/data/image/

final fileDirectoryWindows = Uri.directory('/data/images', windows: true);
print(fileDirectoryWindows); //  file:///data/images/
```

## 从字符串创建 URI

要根据字符串创建 URI，请使用 [Uri.parse] 或 [Uri.tryParse]：

```dart
final uri = Uri.parse(
    'https://dart.dev/libraries/dart-core#utility-classes');
print(uri); // https://dart.dev
print(uri.isScheme('https')); // true
print(uri.origin); // https://dart.dev
print(uri.host); // dart.dev
print(uri.authority); // dart.dev
print(uri.port); // 443
print(uri.path); // libraries/dart-core
print(uri.pathSegments); // [libraries, dart-core]
print(uri.fragment); // utility-classes
print(uri.hasQuery); // false
print(uri.data); // null
```

**另请参阅：**

- [`dart:core` 简介][libtour] 中的 [URI][uris]
- [RFC-3986](https://tools.ietf.org/html/rfc3986)
- [RFC-2396](https://tools.ietf.org/html/rfc2396)
- [RFC-2045](https://tools.ietf.org/html/rfc2045)

[uris]: https://dart.dev/libraries/dart-core#uris [libtour]: https://dart.dev/libraries/dart-core

## 构造函数

### new

```dart
Uri({
  String? scheme,
  String? userInfo,
  String? host,
  int? port,
  String? path,
  Iterable<String>? pathSegments,
  String? query,
  Map<String, dynamic>? queryParameters,
  String? fragment,
})
```

根据各个组成部分创建一个新的 URI。

每个组成部分都通过一个命名参数设置，可以提供任意数量的组成部分。[path] 和 [query] 组成部分都可以通过两种不同的命名参数之一来设置。

方案（scheme）组成部分通过 [scheme] 设置，会被规范化为全部小写字母。如果省略 scheme 或其为空，该 URI 将不含方案部分。

权限（authority）组成部分中的用户信息部分通过 [userInfo] 设置，默认为空字符串，此时会从该 URI 的字符串表示中省略。

权限组成部分中的主机部分通过 [host] 设置。host 可以是主机名、IPv4 地址，或用 `'['` 和 `']'` 包裹的 IPv6 地址。如果 host 包含 ':' 字符，且尚未提供 `'['` 和 `']'`，则会自动添加。host 会被规范化为全部小写字母。

权限组成部分中的端口部分通过 [port] 设置。如果省略 [port] 或其为 `null`，则隐含使用该 URI 方案的默认端口，等价于显式传入该端口。可识别的方案及其默认端口为 "http"（80）和 "https"（443），其他所有方案的默认端口都视为零。

如果提供了 `userInfo`、`host` 或 `port` 中的任意一个，则根据 [hasAuthority] 的定义，该 URI 具有权限部分。

path 组成部分通过 [path] 或 [pathSegments] 之一设置。使用 [path] 时，它应当是一个有效的 URI 路径，但除了通用分隔符 ':/@[]?#' 之外的非法字符，必要时会被转义；反斜杠 `\` 会被转换为斜杠 `/`。使用 [pathSegments] 时，提供的每个片段都会先经过百分号编码，再用正斜杠分隔符连接起来。

path 片段的百分号编码会对除未保留字符以及以下字符列表之外的所有字符进行编码：`!$&'()*+,;=:@`。如果其他组成部分要求使用绝对路径，且路径尚未以斜杠 `/` 开头，则会在其前面添加一个斜杠。

query 组成部分通过 [query] 或 [queryParameters] 之一设置。使用 [query] 时，提供的字符串应当是一个有效的 URI 查询串，但除通用分隔符之外的非法字符，必要时会被转义。使用 [queryParameters] 时，query 会根据提供的映射构建：映射中的每个键和值都会经过百分号编码，再用等号和 & 符号连接起来。映射中的值必须是 `null`、字符串，或者字符串的 [Iterable]；可迭代对象对应同一个键的多个值，空的可迭代对象或 `null` 则对应该键没有值。

键和值的百分号编码会对除未保留字符之外的所有字符进行编码，并将空格替换为 `+`。如果 [query] 为空字符串，等价于省略它；要得到实际的空查询部分，应为 [queryParameters] 传入一个空映射。

如果 [query] 和 [queryParameters] 都被省略或为 `null`，该 URI 不含查询部分。

fragment 组成部分通过 [fragment] 设置，它应当是一个有效的 URI 片段，但除通用分隔符之外的非法字符，必要时会被转义。如果省略 [fragment] 或其为 `null`，该 URI 不含片段部分。

示例：

```dart
final httpsUri = Uri(
    scheme: 'https',
    host: 'dart.dev',
    path: 'language/built-in-types',
    fragment: 'numbers');
print(httpsUri); // https://dart.dev/language/built-in-types#numbers

final mailtoUri = Uri(
    scheme: 'mailto',
    path: 'John.Doe@example.com',
    queryParameters: {'subject': 'Example'});
print(mailtoUri); // mailto:John.Doe@example.com?subject=Example
```

### dataFromBytes

```dart
Uri.dataFromBytes(
  List<int> bytes, {
  String mimeType = "application/octet-stream",
  Map<String, String>? parameters,
  bool percentEncoded = false,
})
```

创建一个包含 [bytes] 编码的 `data:` URI。

默认对字节使用 Base64 编码；但如果 [percentEncoded] 为 `true`，则改为对字节使用百分号编码（任何非 ASCII 或非合法 ASCII 字符的字节都会被替换为百分号编码）。

要读回字节，请使用 [UriData.contentAsBytes]。

其默认 MIME 类型为 `application/octet-stream`。[mimeType] 和 [parameters] 会被添加到创建的 URI 中；如果其中包含数据 URI 不允许的字符，该字符会被百分号转义；如果字符是非 ASCII 的，会先进行 UTF-8 编码，再对字节进行百分号编码。

示例：

```dart
final uri = Uri.dataFromBytes([68, 97, 114, 116]);
print(uri); // data:application/octet-stream;base64,RGFydA==
```

### dataFromString

```dart
Uri.dataFromString(
  String content, {
  String? mimeType,
  Encoding? encoding,
  Map<String, String>? parameters,
  bool base64 = false,
})
```

创建一个包含 [content] 字符串的 `data:` URI。

使用 [encoding]，或使用 [parameters] 中指定的字符集（如果未指定或无法识别，则默认使用 US-ASCII）将内容转换为字节，然后将这些字节编码进最终生成的数据 URI 中。

默认使用百分号编码（任何非 ASCII 或对 URI 无效的字节都会被替换为百分号编码）。如果 [base64] 为 true，则改为使用 [base64] 编码这些字节。

如果未提供 [encoding]，且 [parameters] 中存在 `charset` 项，会使用 [Encoding.getByName] 查找该名称；如果查找到对应的编码，就用该编码将 [content] 转换为字节。如果同时提供了 [encoding] 和 [parameters] 中的字符集，二者应当一致，否则解码时将无法利用 charset 参数来确定编码方式。

如果提供了 [mimeType] 和/或 [parameters]，它们会被添加到创建的 URI 中；如果其中包含数据 URI 不允许的字符，该字符会被百分号转义；如果字符是非 ASCII 的，会先进行 UTF-8 编码，再对字节进行百分号编码。数据 URI 中省略 [mimeType] 意味着 `text/plain`，正如省略 `charset` 参数默认意味着 `US-ASCII` 一样。

要读回内容，请使用 [UriData.contentAsString]。

示例：

```dart
final uri = Uri.dataFromString(
  'example content',
  mimeType: 'text/plain',
  parameters: <String, String>{'search': 'file', 'max': '10'},
);
print(uri); // data:;search=name;max=10,example%20content
```

### directory

```dart
Uri.directory(String path, {bool? windows})
```

与 [Uri.file] 类似，区别在于非空的 URI 路径会以斜杠结尾。

如果 [path] 非空，且不以目录分隔符结尾，则会在返回的 URI 路径末尾添加一个斜杠。在其他所有情况下，结果与 `Uri.file` 返回的结果相同。

示例：

```dart
final fileDirectory = Uri.directory('data/images', windows: false);
print(fileDirectory); // data/images/

final fileDirectoryWindows =
   Uri.directory(r'C:\data\images', windows: true);
print(fileDirectoryWindows); // file:///C:/data/images/
```

### file

```dart
Uri.file(String path, {bool? windows})
```

根据绝对或相对文件路径创建一个新的 file URI。

文件路径通过 [path] 传入。

该路径会按 Windows 或非 Windows 语义进行解释。

在非 Windows 语义下，输入 [path] 中使用斜杠（`/`）分隔各路径片段。

在 Windows 语义下，输入 [path] 中使用反斜杠（`\`）和正斜杠（`/`）分隔各路径片段；但如果路径以 `\\?\` 开头，则 [path] 中只使用反斜杠（`\`）分隔各路径片段。

如果路径以路径分隔符开头，会创建一个绝对 URI（方案为 `file`，权限为空）；否则会创建一个不含方案或权限的相对 URI 引用。这条规则有一个例外：当使用 Windows 语义，且路径以驱动器盘符加冒号（":"）再加路径分隔符开头时，会创建一个绝对 URI。

默认使用 Windows 语义还是非 Windows 语义，取决于运行 Dart 的平台。在独立虚拟机中运行时，虚拟机会根据操作系统自动检测；在浏览器中运行时，始终使用非 Windows 语义。

要覆盖这种自动检测机制，请为 [windows] 传入一个值：传入 `true` 将使用 Windows 语义，传入 `false` 将使用非 Windows 语义。

使用非 Windows 语义的示例：

```dart
// xxx/yyy
Uri.file('xxx/yyy', windows: false);

// xxx/yyy/
Uri.file('xxx/yyy/', windows: false);

// file:///xxx/yyy
Uri.file('/xxx/yyy', windows: false);

// file:///xxx/yyy/
Uri.file('/xxx/yyy/', windows: false);

// C%3A
Uri.file('C:', windows: false);
```

使用 Windows 语义的示例：

```dart
// xxx/yyy
Uri.file(r'xxx\yyy', windows: true);

// xxx/yyy/
Uri.file(r'xxx\yyy\', windows: true);

file:///xxx/yyy
Uri.file(r'\xxx\yyy', windows: true);

file:///xxx/yyy/
Uri.file(r'\xxx\yyy/', windows: true);

// file:///C:/xxx/yyy
Uri.file(r'C:\xxx\yyy', windows: true);

// 这会抛出错误。带驱动器盘符但后面没有路径的写法是不允许的。
Uri.file(r'C:', windows: true);

// 这会抛出错误。带驱动器盘符的路径不是绝对路径。
Uri.file(r'C:xxx\yyy', windows: true);

// file://server/share/file
Uri.file(r'\\server\share\file', windows: true);
```

如果传入的路径不是有效的文件路径，会抛出错误。

### http

```dart
Uri.http(
  String authority, [
  String unencodedPath,
  Map<String, dynamic>? queryParameters,
])
```

根据权限、路径和查询创建一个新的 `http` URI。

示例：

```dart
var uri = Uri.http('example.org', '/path', { 'q' : 'dart' });
print(uri); // http://example.org/path?q=dart

uri = Uri.http('user:password@localhost:8080', '');
print(uri); // http://user:password@localhost:8080

uri = Uri.http('example.org', 'a b');
print(uri); // http://example.org/a%20b

uri = Uri.http('example.org', '/a%2F');
print(uri); // http://example.org/a%252F
```

`scheme` 始终被设为 `http`。

`userInfo`、`host` 和 `port` 组成部分根据 [authority] 参数设置。如果 `authority` 为 `null` 或为空，创建出的 `Uri` 将不含权限部分，也无法直接当作必须具有非空 host 的 HTTP URL 使用。

`path` 组成部分根据 [unencodedPath] 参数设置。传入的路径不能是已编码的，因为该构造函数会自行编码路径；只有 `/` 会被识别为路径分隔符。如果省略，path 默认为空。

`query` 组成部分根据可选的 [queryParameters] 参数设置。

### https

```dart
Uri.https(
  String authority, [
  String unencodedPath,
  Map<String, dynamic>? queryParameters,
])
```

根据权限、路径和查询创建一个新的 `https` URI。

此构造函数与 [Uri.http] 相同，只是方案设为 `https`。

示例：

```dart
var uri = Uri.https('example.org', '/path', {'q': 'dart'});
print(uri); // https://example.org/path?q=dart

uri = Uri.https('user:password@localhost:8080', '');
print(uri); // https://user:password@localhost:8080

uri = Uri.https('example.org', 'a b');
print(uri); // https://example.org/a%20b

uri = Uri.https('example.org', '/a%2F');
print(uri); // https://example.org/a%252F
```

## 静态属性

### base

no setter
当前平台自然对应的基础 URI。

在浏览器中运行时，这是当前页面的当前 URL（来自 `window.location.href`）。

不在浏览器中运行时，这是引用当前工作目录的 file URI。

## 静态方法

### decodeComponent

```dart
String decodeComponent(String encodedComponent)
```

解码 [encodedComponent] 中的百分号编码。

请注意，解码某个 URI 组成部分可能会改变其含义，因为部分解码后的字符可能正是特定 URI 组成部分类型的分隔符。在解码各个部分之前，务必先根据该组成部分对应的分隔符对 URI 组成部分进行拆分。

对于处理 [path] 和 [query] 组成部分，可以考虑使用 [pathSegments] 和 [queryParameters] 来直接获取拆分并解码后的组成部分。

示例：

```dart
final decoded =
    Uri.decodeComponent('http%3A%2F%2Fexample.com%2Fsearch%3DDart');
print(decoded); // http://example.com/search=Dart
```

### decodeFull

```dart
String decodeFull(String uri)
```

解码 [uri] 中的百分号编码。

请注意，解码整个 URI 可能会改变其含义，因为部分解码后的字符可能是保留字符。在大多数情况下，应先使用 [Uri.parse] 将已编码的 URI 解析为各个组成部分，再分别解码各部分。

示例：

```dart
final decoded =
    Uri.decodeFull('https://example.com/api/query?search=%20dart%20is');
print(decoded); // https://example.com/api/query?search= dart is
```

### decodeQueryComponent

```dart
String decodeQueryComponent(
  String encodedComponent, {
  Encoding encoding = utf8,
})
```

解码 [encodedComponent] 中的百分号编码，并将加号转换为空格。

它会将解码后的字符构建为字节列表，然后使用 [encoding] 将该字节列表解码为字符串。默认编码为 UTF-8。

### encodeComponent

```dart
String encodeComponent(String component)
```

使用百分号编码对字符串 [component] 进行编码，使其可以安全地作为字面量用作 URI 组成部分。

除大写和小写字母、数字，以及字符 `-_.!~*'()` 之外的所有字符都会被百分号编码。这是 RFC 2396 中规定的字符集，也是 ECMA-262 第 5.1 版中 encodeUriComponent 所使用的字符集。

手动编码路径片段或查询组成部分时，请记得在构建路径或查询字符串之前分别对每个部分进行编码。

要编码查询部分，可以考虑使用 [encodeQueryComponent]。

要避免显式编码的需要，可以在构造 [Uri] 时使用可选的 [pathSegments] 和 [queryParameters] 命名参数。

示例：

```dart
const request = 'http://example.com/search=Dart';
final encoded = Uri.encodeComponent(request);
print(encoded); // http%3A%2F%2Fexample.com%2Fsearch%3DDart
```

### encodeFull

```dart
String encodeFull(String uri)
```

使用百分号编码对字符串 [uri] 进行编码，使其可以安全地作为字面量用作完整 URI。

除大写和小写字母、数字，以及字符 `!#$&'()*+,-./:;=?@_~` 之外的所有字符都会被百分号编码。这是 ECMA-262 第 5.1 版中为 encodeURI 函数规定的字符集。

示例：

```dart
final encoded =
    Uri.encodeFull('https://example.com/api/query?search= dart is');
print(encoded); // https://example.com/api/query?search=%20dart%20is
```

### encodeQueryComponent

```dart
String encodeQueryComponent(
  String component, {
  Encoding encoding = utf8,
})
```

按照 HTML 4.01 中关于将 HTML 表单提交编码为查询字符串组成部分的规则，对字符串 [component] 进行编码。

该组成部分首先使用 [encoding] 编码为字节，默认使用 [utf8] 编码，它会保留所有不需要编码的字符。

随后，得到的字节会被"百分号编码"：这会将空格（U+0020）转换为加号（'+'），并将所有不是 ASCII 十进制数字、字母，或 '-._~' 之一的字节，写成百分号 '%' 加该字节的两位十六进制表示。

请注意，被百分号编码的字符集是 HTML 4.01 要求的一个超集，因为 HTML 4.01 是通过引用 RFC 1738 来定义保留字符的。

手动编码查询组成部分时，请记得在构建查询字符串之前分别对每个部分进行编码。

要避免显式编码查询部分的需要，可以在构造 [Uri] 时使用可选的 [queryParameters] 命名参数。

更多细节参见 https://www.w3.org/TR/html401/interact/forms.html#h-17.13.4.2 。

### parse

```dart
Uri parse(String uri, [int start = 0, int? end])
```

通过解析 URI 字符串创建一个新的 `Uri` 对象。

如果提供了 [start] 和 [end]，它们必须指定 [uri] 的一个有效子字符串，只有从 `start` 到 `end` 的子字符串会被解析为 URI。

如果字符串 [uri] 作为 URI 或 URI 引用无效，将抛出 [FormatException]。

示例：

```dart
final uri =
    Uri.parse('https://example.com/api/fetch?limit=10,20,30&max=100');
print(uri); // https://example.com/api/fetch?limit=10,20,30&max=100

Uri.parse('::Not valid URI::'); // 抛出 FormatException。
```

### parseIPv4Address

```dart
List<int> parseIPv4Address(
  String host, [
  @Since('3.10') int start = 0,
  @Since('3.10') int? end,
])
```

将 [host] 解析为一个 IP 版本 4（IPv4）地址，以网络字节序（大端序）的 4 字节列表形式返回该地址。

如果提供了 [start] 和 [end]，只解析该范围（必须是 [host] 的有效范围）。默认为 [host] 的全部内容。

如果（该范围内的）[host] 不是合法的 IPv4 地址表示（即形如 `<octet>.<octet>.<octet>.<octet>`，其中每个 octet 都是 0 到 255 范围内、不含前导零的十进制数字），将抛出 [FormatException]。

### parseIPv6Address

```dart
List<int> parseIPv6Address(String host, [int start = 0, int? end])
```

将 [host] 解析为一个 IP 版本 6（IPv6）地址。

以网络字节序（大端序）的 16 字节列表形式返回该地址。

如果 [host] 不是合法的 IPv6 地址表示，将抛出 [FormatException]。

作用于从 [start] 到 [end] 的子字符串。如果省略 [end]，默认为字符串末尾。

以下是一些 IPv6 地址的示例：

- `::1`
- `FEDC:BA98:7654:3210:FEDC:BA98:7654:3210`
- `3ffe:2a00:100:7031::1`
- `::FFFF:129.144.52.38`
- `2010:836B:4179::836B:4179`

IPv6 地址的语法如下：

```
IPv6address ::=                           (h16 ":"){6} ls32
              |                      "::" (h16 ":"){5} ls32
              | (               h16) "::" (h16 ":"){4} ls32
              | ((h16 ":"){0,1} h16) "::" (h16 ":"){3} ls32
              | ((h16 ":"){0,2} h16) "::" (h16 ":"){2} ls32
              | ((h16 ":"){0,3} h16) "::"  h16 ":"     ls32
              | ((h16 ":"){0,4} h16) "::"              ls32
              | ((h16 ":"){0,5} h16) "::"              h16
              | ((h16 ":"){0,6} h16) "::"
ls32        ::= (h16 ":" h16) | IPv4address
                ;; least-significant 32 bits of address
h16         ::= HEXDIG{1,4}
                ;; 16 bits of address represented in hexadecimal
```

也就是说：

- 由 `:` 分隔的八组 1 到 4 位十六进制数字；或者
- 一到七组由 `:` 分隔的这类数字，其中恰好一对数字之间用 `::` 分隔，或者以 `::` 开头或结尾；
- 以上任意一种情况下，末尾两组由 `:` 分隔的数字可替换为一个 IPv4 地址。

带区域 ID（zone ID，出自 RFC 6874）的 IPv6 地址，是一个 IPv6 地址后跟 `%25`（转义后的 `%`）以及合法的区域字符。

````
IPv6addrz ::= IPv6address "%25" ZoneID
ZoneID    ::= (unreserved | pct-encoded)+
```.

### splitQueryString

```dart
Map<String, String> splitQueryString(
  String query, {
  Encoding encoding = utf8,
})
````

按照 [HTML 4.01 规范 17.13.4 节](https://www.w3.org/TR/REC-html40/interact/forms.html#h-17.13.4 "HTML 4.01 section 17.13.4") 为 FORM 提交所规定的规则，将 [query] 拆分为一个映射。

返回的映射中每个键和值都已解码。如果 [query] 为空字符串，返回一个空映射。

查询字符串中没有值的键会被映射为空字符串。

每个查询组成部分都使用 [encoding] 解码，默认编码为 UTF-8。

示例：

```dart import:convert
final queryStringMap =
    Uri.splitQueryString('limit=10&max=100&search=Dart%20is%20fun');
print(jsonEncode(queryStringMap));
// {"limit":"10","max":"100","search":"Dart is fun"}

```

### tryParse

```dart
Uri? tryParse(String uri, [int start = 0, int? end])
```

通过解析 URI 字符串创建一个新的 `Uri` 对象。

如果提供了 [start] 和 [end]，它们必须指定 [uri] 的一个有效子字符串，只有从 `start` 到 `end` 的子字符串会被解析为 URI。

如果字符串 [uri] 作为 URI 或 URI 引用无效，返回 `null`。

示例：

```dart
final uri = Uri.tryParse(
    'https://dart.dev/libraries/dart-core#utility-classes', 0, 16);
print(uri); // https://dart.dev

var notUri = Uri.tryParse('::Not valid URI::');
print(notUri); // null
```

## 实例属性

### authority

no setter
权限组成部分。

权限由 [userInfo]、[host] 和 [port] 各部分格式化而成。

如果不存在权限组成部分，该值为空字符串。

### data

no setter
访问 `data:` URI 的结构。

对于 `data:` URI 返回一个 [UriData] 对象，对于所有其他 URI 返回 `null`。该 [UriData] 对象可用于访问 `data:` URI 的媒体类型和数据。

### fragment

no setter
片段标识符组成部分。

如果不存在片段标识符组成部分，该值为空字符串。

### hasAbsolutePath

no setter
该 URI 是否具有绝对路径（以 '/' 开头）。

### hasAuthority

no setter
该 URI 是否具有 [authority] 组成部分。

### hasEmptyPath

no setter
该 URI 的路径是否为空。

### hasFragment

no setter
该 URI 是否具有片段部分。

### hasPort

no setter
该 URI 是否具有显式端口。

如果端口号是默认端口号（对于无法识别的方案为零，http 为 80、https 为 443 这两种方案可被识别），则该端口会被视为隐式的，并从 URI 中省略。

### hasQuery

no setter
该 URI 是否具有查询部分。

### hasScheme

no setter
该 URI 是否具有 [scheme] 组成部分。

### hashCode

no setter
返回按 `toString().hashCode` 计算得到的哈希码。

这保证了具有相同规范化字符串表示的 URI 拥有相同的哈希码。

### host

no setter
权限组成部分中的 host 部分。

如果不存在权限组成部分（因而也就没有 host），该值为空字符串。

如果 host 是 IPv6 地址，会去掉外层的 `[` 和 `]`。

host 字符串不区分大小写，返回的主机名会被规范化为小写字母，其中的百分号转义使用大写字母。

### isAbsolute

no setter
该 URI 是否为绝对 URI。

按照 RFC 3986 的定义，一个 URI 只要具有方案且不含片段，就是绝对 URI。

### origin

no setter
对于 http 和 https 方案，以 scheme://host:port 的形式返回该 URI 的来源（origin）。

如果方案不是 "http" 或 "https"，或者主机名缺失或为空，则视为错误。

参见：https://www.w3.org/TR/2011/WD-html5-20110405/origin-0.html#origin

### path

no setter
路径组成部分。

该路径是表示 URI 路径部分的实际子字符串，并在必要处进行了编码。要直接访问解码后的路径，请使用 [pathSegments]。

如果不存在路径组成部分，该路径值为空字符串。

### pathSegments

no setter
将 URI 路径拆分成的各个片段。

列表中的每个片段都已解码。如果路径为空，将返回空列表。开头的斜杠 `/` 不影响返回的片段。

该列表不可修改，任何试图改变它的调用都会抛出 [UnsupportedError]。

### port

no setter
权限组成部分中的端口部分。

如果权限组成部分中没有端口号，该值为默认端口：http 为 80，https 为 443，其他情况为 0。

### query

no setter
查询组成部分。

该值是表示 URI 查询部分的实际子字符串，并在必要处进行了编码。要直接访问解码后的查询，请使用 [queryParameters]。

如果不存在查询组成部分，该值为空字符串。

### queryParameters

no setter
按照 [HTML 4.01 规范 17.13.4 节](https://www.w3.org/TR/REC-html40/interact/forms.html#h-17.13.4 "HTML 4.01 section 17.13.4") 为 FORM 提交所规定的规则，将 URI 查询拆分成的一个映射。

结果映射中每个键和值都已解码。如果不存在查询，返回空映射。

查询字符串中没有值的键会被映射为空字符串。如果某个键在查询字符串中出现多次，会被映射为可能值中的任意一个。[queryParametersAll] 获取器可以提供一个将键映射到其所有值的映射。

示例：

```dart import:convert
final uri =
    Uri.parse('https://example.com/api/fetch?limit=10,20,30&max=100');
print(jsonEncode(uri.queryParameters));
// {"limit":"10,20,30","max":"100"}
```

该映射不可修改。

### queryParametersAll

no setter
按照 [HTML 4.01 规范 17.13.4 节](https://www.w3.org/TR/REC-html40/interact/forms.html#h-17.13.4 "HTML 4.01 section 17.13.4") 为 FORM 提交所规定的规则，返回将 URI 查询拆分成的一个映射。

结果映射中每个键和值都已解码。如果不存在查询，该映射为空。

各个键被映射为其值组成的列表。如果某个键只出现一次，其值是一个单元素列表。如果某个键没有值，该次出现使用空字符串作为其值。

示例：

```dart import:convert
final uri =
    Uri.parse('https://example.com/api/fetch?limit=10&limit=20&limit=30&max=100');
print(jsonEncode(uri.queryParametersAll)); // {"limit":["10","20","30"],"max":["100"]}
```

该映射及其中包含的列表均不可修改。

### scheme

no setter
该 URI 的方案组成部分。

如果不存在方案组成部分，该值为空字符串。

URI 方案不区分大小写，返回的方案会被规范化为小写字母。

### userInfo

no setter
权限组成部分中的用户信息部分。

如果权限组成部分中不含用户信息，该值为空字符串。

## 实例方法

### isScheme

```dart
bool isScheme(String scheme)
```

此 [Uri] 的方案是否为 [scheme]。

[scheme] 应当与 [Uri.scheme] 返回的值相同，但不必规范化为小写字母。

示例：

```dart
var uri = Uri.parse('http://example.com');
print(uri.isScheme('HTTP')); // true

final uriNoScheme = Uri(host: 'example.com');
print(uriNoScheme.isScheme('HTTP')); // false
```

空的 [scheme] 字符串匹配不含方案的 URI（即 [hasScheme] 返回 false 的 URI）。

### normalizePath

```dart
Uri normalizePath()
```

返回一个路径已被规范化的 URI。

规范化后的路径不包含 `.` 片段，也不包含非开头位置的 `..` 片段。只有不含方案或权限的相对路径才可以包含开头的 `..` 片段；以 `/` 开头的路径也会丢弃任何开头的 `..` 片段。

此方法使用与 `Uri().resolve(this)` 相同的规范化策略。

除路径外，不会改变该 URI 的任何其他部分。

`Uri` 的默认实现总是会对路径进行规范化，因此调用此函数不会产生任何效果。

### removeFragment

```dart
Uri removeFragment()
```

创建一个与此 URI 唯一区别在于不含片段的 `Uri`。

如果此 `Uri` 本就不含片段，将返回其自身。

示例：

```dart
final uri =
    Uri.parse('https://example.org:8080/foo/bar#frag').removeFragment();
print(uri); // https://example.org:8080/foo/bar
```

### replace

```dart
Uri replace({
  String? scheme,
  String? userInfo,
  String? host,
  int? port,
  String? path,
  Iterable<String>? pathSegments,
  String? query,
  Map<String, dynamic>? queryParameters,
  String? fragment,
})
```

基于此 URI 创建一个新的 `Uri`，但替换其中的某些部分。

此方法接受与 [Uri] 构造函数相同的参数，含义也相同。

[path] 和 [pathSegments] 至多只能提供其中一个；同样，[query] 和 [queryParameters] 至多只能提供其中一个。

任何未提供的部分，都会默认使用此 `Uri` 实例中对应的值。

此方法不同于以层次化方式进行覆盖的 [Uri.resolve]，它可以单独替换 `Uri` 的各个部分。

示例：

```dart
final uri1 = Uri.parse(
    'https://dart.dev/libraries/dart-core#utility-classes');

final uri2 = uri1.replace(
    scheme: 'https',
    path: 'libraries/dart-core',
    fragment: 'uris');
print(uri2); // https://dart.dev/libraries/dart-core#uris
```

此方法的效果类似于使用 `Uri` 构造函数，同时从此 `Uri` 中取部分参数。示例：

```dart continued
final Uri uri3 = Uri(
    scheme: 'https',
    userInfo: uri1.userInfo,
    host: uri1.host,
    port: uri2.port,
    path: 'language/built-in-types',
    query: uri1.query,
    fragment: null);
print(uri3); // https://dart.dev/language/built-in-types
```

使用此方法可以看作是上面这种 `Uri` 构造函数调用的简写形式，而且由于取自此 `Uri` 的各部分无需重新校验有效性，可能还会略快一些。

### resolve

```dart
Uri resolve(String reference)
```

将 [reference] 解析为相对于 `this` 的 URI。

首先使用 [Uri.parse] 将 [reference] 转换为一个 URI，然后将得到的 URI 相对于 `this` 进行解析。

返回解析后的 URI。

详见 [resolveUri]。

### resolveUri

```dart
Uri resolveUri(Uri reference)
```

将 [reference] 解析为相对于 `this` 的 URI。

返回解析后的 URI。

解析引用所用的"转换引用（Transform Reference）"算法在 [RFC-3986 第 5 节](https://tools.ietf.org/html/rfc3986#section-5 "RFC-1123") 中描述。

该算法经过更新，以处理基础 URI 只是一个相对路径的情况——即当它不含方案和权限，且路径不以斜杠开头时。在这种情况下，各路径会直接组合而不去除开头的 ".."，且空路径不会被转换为 "/"。

### toFilePath

```dart
String toFilePath({bool? windows})
```

根据 file URI 创建文件路径。

返回的路径可能符合 Windows 语义或非 Windows 语义。

对于非 Windows 语义，使用斜杠（"/"）分隔各路径片段。

对于 Windows 语义，使用反斜杠（"\\"）分隔符分隔各路径片段。

如果该 URI 是绝对的，路径以路径分隔符开头，除非使用 Windows 语义且第一个路径片段是驱动器盘符。使用 Windows 语义时，URI 中的 host 组成部分会被解释为文件服务器，并返回一个 UNC 路径。

默认使用 Windows 语义还是非 Windows 语义，取决于运行 Dart 的平台。在独立虚拟机中运行时，虚拟机会根据操作系统自动检测；在浏览器中运行时，始终使用非 Windows 语义。

要覆盖这种自动检测机制，请为 [windows] 传入一个值：传入 `true` 将使用 Windows 语义，传入 `false` 将使用非 Windows 语义。

如果该 URI 以斜杠结尾（即最后一个路径组成部分为空），返回的文件路径也会以斜杠结尾。

在 Windows 语义下，以驱动器盘符开头的 URI 不能相对于指定驱动器上的当前驱动器。也就是说，对于 URI `file:///c:abc`，调用 `toFilePath` 会抛出异常，因为在 Windows 上路径片段不能包含冒号。

使用非 Windows 语义的示例（注释中给出调用 toFilePath 的结果）：

```dart
Uri.parse("xxx/yyy");  // xxx/yyy
Uri.parse("xxx/yyy/");  // xxx/yyy/
Uri.parse("file:///xxx/yyy");  // /xxx/yyy
Uri.parse("file:///xxx/yyy/");  // /xxx/yyy/
Uri.parse("file:///C:");  // /C:
Uri.parse("file:///C:a");  // /C:a
```

使用 Windows 语义的示例（注释中给出所得 URI 的结果）：

```dart
Uri.parse("xxx/yyy");  // xxx\yyy
Uri.parse("xxx/yyy/");  // xxx\yyy\
Uri.parse("file:///xxx/yyy");  // \xxx\yyy
Uri.parse("file:///xxx/yyy/");  // \xxx\yyy\
Uri.parse("file:///C:/xxx/yyy");  // C:\xxx\yyy
Uri.parse("file:C:xxx/yyy");  // 抛出异常，因为在 Windows 上
                              // 路径片段不能包含冒号。
Uri.parse("file://server/share/file");  // \\server\share\file
```

如果该 URI 不是 file URI，调用此方法会抛出 [UnsupportedError]。

如果该 URI 无法转换为文件路径，调用此方法会抛出 [UnsupportedError]。

### toString

```dart
String toString()
```

该 URI 的规范化字符串表示。

## 操作符

### ==

```dart
bool operator ==(Object other)
```

如果另一个 URI 具有相同的规范化表示，则该 URI 与其相等。
</content>
