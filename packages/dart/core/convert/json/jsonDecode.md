---
title: jsonDecode
slug: jsonDecode-function
---

```dart
dynamic jsonDecode(
  String source, {
  Object? Function(Object? key, Object? value)? reviver,
})
```

解析字符串并返回结果 JSON 对象。

可选的 [reviver] 函数会在解码过程中，每解析完一个对象或列表属性时调用一次。`key` 参数可以是列表属性的整数索引、对象属性的字符串映射键，或者在处理最终结果时为 `null`。

如果未提供 [reviver]，默认使用恒等函数。

是 `json.decode` 的简写形式。当局部变量遮蔽了全局 [json] 常量时很有用。

示例：

```dart
const jsonString =
    '{"text": "foo", "value": 1, "status": false, "extra": null}';

final data = jsonDecode(jsonString);
print(data['text']); // foo
print(data['value']); // 1
print(data['status']); // false
print(data['extra']); // null

const jsonArray = '''
  [{"text": "foo", "value": 1, "status": true},
   {"text": "bar", "value": 2, "status": false}]
''';

final List<dynamic> dataList = jsonDecode(jsonArray);
print(dataList[0]); // {text: foo, value: 1, status: true}
print(dataList[1]); // {text: bar, value: 2, status: false}

final item = dataList[0];
print(item['text']); // foo
print(item['value']); // 1
print(item['status']); // false
```
