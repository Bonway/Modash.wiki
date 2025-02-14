# Modash 文档说明
## util
### clone_deep
#### 概述
`cloneDeep` 是一个用于执行深拷贝的方法，可以递归地复制 `List`、`Map` 和支持 `toJson/fromJson` 的对象，确保克隆后的对象与原对象相互独立。
#### 方法签名
```dart
import 'dart:convert';

dynamic cloneDeep(dynamic obj, {dynamic Function(Map<String, dynamic>)? fromJson})
```

#### 参数
* obj (dynamic): 需要深拷贝的对象。
* fromJson (Function(Map<String, dynamic>)?): 可选参数，用于还原对象实例。如果 obj 支持 toJson，则可以提供 fromJson 方法以保证克隆后仍然是原类型的对象。

#### 参数
返回 `obj` 的一个深拷贝，确保修改拷贝不会影响原对象。
#### 使用示例
##### 1. 拷贝基本数据类型
```dart
var num1 = 42;
var num2 = cloneDeep(num1);
print(num2); // 42
```
##### 2. 拷贝列表
```dart
var list = [1, 2, 3];
var clonedList = cloneDeep(list);
clonedList.add(4);
print(clonedList); // [1, 2, 3, 4]
print(list);      // [1, 2, 3]  (原数据未受影响)
```
##### 3. 拷贝 Map
```dart
var map = {'name': 'Alice', 'age': 30};
var clonedMap = cloneDeep(map);
clonedMap['name'] = 'Bob';
print(clonedMap['name']); // Bob
print(map['name']);       // Alice (原数据未受影响)
```
##### 4. 拷贝支持 toJson/fromJson 的对象
```dart
class User {
  String? name;
  int? age;

  User({this.name, this.age});

  factory User.fromJson(Map<String, dynamic> json) => User(
        name: json["name"],
        age: json["age"],
      );

  Map<String, dynamic> toJson() => {
        "name": name,
        "age": age,
      };
}

var user = User(name: 'Alice', age: 30);
var clonedUser = cloneDeep(user, fromJson: User.fromJson);
clonedUser.name = 'Bob';

print(user.name);       // Alice (原数据未受影响)
print(clonedUser.name); // Bob
```
#### 处理逻辑
1. 如果 `obj` 是 `num`、`String`、`bool`，直接返回。
2. 如果 `obj` 是 `List`，递归拷贝所有元素。
3. 如果 `obj` 是 `Map`，递归拷贝所有键值对。
4. 如果 `obj` 支持 `toJson` 方法，则序列化后反序列化，并使用 `fromJson` 还原。
5. 如果无法处理，则直接返回原对象。
#### 注意事项
* `cloneDeep` 依赖 `jsonEncode/jsonDecode` 来深拷贝对象，因此对象必须支持 `toJson`。
* 如果 `fromJson` 为空，则返回的是 `Map<String, dynamic>`。
* 不支持 `Function`、`Future` 等无法序列化的对象。
#### 结论
`cloneDeep` 是一个高效、灵活的深拷贝方法，适用于 `Dart/Flutter` 开发，特别是在需要复制复杂数据结构时非常有用。