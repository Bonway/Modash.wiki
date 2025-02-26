# Modash 文档说明
## function
### throttle
#### 概述
`throttle` 是一个函数节流工具，用于限制函数在特定时间间隔内的执行次数。它适用于需要频繁触发的场景，比如滚动事件、窗口调整大小等，可以有效防止因频繁调用导致的性能问题。
#### 方法签名
```dart
void Function() throttle({int? timeout});
void Function(T) throttle<T>({int? timeout});
```
* `timeout`（可选）：防抖时间（毫秒），默认 500ms。

#### 使用示例
##### 1. 节流无参数函数
适用于 窗口调整、滚动事件等场景：
```dart
import 'package:modash/modash.dart';

void onResize() {
  print("窗口大小调整");
}

// 创建节流函数（200ms内只会执行一次）
var throttledResize = onResize.throttle(timeout: 200);

void main() {
  throttledResize();
  throttledResize();
  throttledResize();
  // 只会在 200ms 内执行一次 throttledResize()
}
```
##### 2. 节流带参数函数
适用于 频繁触发的事件处理：
```dart
import 'package:modash/modash.dart';

void onScroll(String direction) {
  print("滚动方向：$direction");
}

// 创建节流函数（300ms内只会触发一次）
var throttledScroll = onScroll.throttle(timeout: 300);

void main() {
  throttledScroll("向下");
  throttledScroll("向上");
  throttledScroll("向右");
  // 300ms 后，只会执行 onScroll("向右")
}
```
#### 工作原理
1.	在 timeout 时间内多次调用，只会保留第一次调用，后续调用会被忽略。
2.	调用时立即执行目标函数，并在 timeout 时间内禁用后续调用，等待时间结束后再次允许调用。
3.	支持无参数和带参数的函数，适用于不同场景。
#### 典型应用场景
* 窗口大小调整事件（优化 UI 重绘）
* 滚动事件（减少性能消耗）
* 按钮点击（防止短时间内重复触发）

#### 结论
* throttle 限制高频调用，提升性能，优化用户体验。
* 支持无参数和带参数，适配不同业务需求。
* 默认防抖时间 500ms，可自定义 timeout。
