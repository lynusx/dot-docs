---
title: jsonEncode
slug: jsonEncode-function
---

```dart
String jsonEncode(
  Object? object, {
  Object? Function(Object? nonEncodable)? toEncodable,
})
```

将 [object] 转换为 JSON 字符串。

如果 value 中包含无法直接编码为 JSON 字符串的对象（即不是数字、布尔值、字符串、null、列表，也不是以字符串为键的映射），则会使用 [toEncodable] 函数将其转换为一个必须可直接编码的对象。

如果省略 [toEncodable]，则默认使用一个函数，该函数会对不可编码的对象调用 `.toJson()` 并返回其结果。

是 `json.encode` 的简写形式。当局部变量遮蔽了全局 [json] 常量时很有用。

示例：

```dart
const data = {'text': 'foo', 'value': 2, 'status': false, 'extra': null};
final String jsonString = jsonEncode(data);
print(jsonString); // {"text":"foo","value":2,"status":false,"extra":null}
```

将原本不受支持的对象转换为自定义 JSON 格式的示例：

```dart
class CustomClass {
  final String text;
  final int value;
  CustomClass({required this.text, required this.value});
  CustomClass.fromJson(Map<String, dynamic> json)
      : text = json['text'],
        value = json['value'];

  static Map<String, dynamic> toJson(CustomClass value) =>
      {'text': value.text, 'value': value.value};
}

void main() {
  final CustomClass cc = CustomClass(text: 'Dart', value: 123);
  final jsonText = jsonEncode({'cc': cc},
      toEncodable: (Object? value) => value is CustomClass
          ? CustomClass.toJson(value)
          : throw UnsupportedError('Cannot convert to JSON: $value'));
  print(jsonText); // {"cc":{"text":"Dart","value":123}}
}
```
