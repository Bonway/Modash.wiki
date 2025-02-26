# Modash 文档说明
## function
### debounce
#### 概述
`debounce` 是一个函数防抖工具，用于限制高频率调用函数的执行次数，确保函数在指定时间间隔内只执行一次。适用于搜索输入、按钮点击等场景，避免短时间内频繁触发回调。
#### 方法签名
```dart
void Function() debounce({int? timeout});
void Function(T) debounce<T>({int? timeout});
```
* `timeout`（可选）：防抖时间（毫秒），默认 500ms。

#### 使用示例
##### 1. 防抖无参数函数
适用于 搜索、按钮点击防抖 等场景：
```dart
import 'package:modash/modash.dart';

void onButtonClick() {
  print("按钮被点击");
}

// 创建防抖函数（200ms内只会触发最后一次点击）
var debouncedClick = onButtonClick.debounce(timeout: 200);

void main() {
  debouncedClick();
  debouncedClick();
  debouncedClick();
  // 只会在 200ms 后执行最后一次 debouncedClick()
}
```
##### 2. 防抖带参数函数
适用于 输入框实时搜索防抖：
```dart
import 'package:modash/modash.dart';

void onSearch(String query) {
  print("搜索：$query");
}

// 创建防抖函数（300ms内只会触发最后一次搜索）
var debouncedSearch = onSearch.debounce(timeout: 300);

void main() {
  debouncedSearch("Fl");
  debouncedSearch("Flutter");
  debouncedSearch("Flutter Debounce");
  // 300ms 后，只会执行 onSearch("Flutter Debounce")
}
```
#### 工作原理
1.	在 timeout 时间内多次调用，则之前的调用全部作废，仅保留最后一次。
2.	调用时不会立即执行，而是在 timeout 时间后执行最后一次。
3.	支持无参数和带参数的函数，适用于不同场景。
#### 典型应用场景
* 搜索框输入防抖（减少 API 请求次数）
* 按钮点击防抖（防止短时间内多次点击）
* 窗口大小调整事件（优化 UI 重绘）

#### 结论
* debounce 限制高频调用，提升性能，优化用户体验。
* 支持无参数和带参数，适配不同业务需求。
* 默认防抖时间 500ms，可自定义 timeout。
