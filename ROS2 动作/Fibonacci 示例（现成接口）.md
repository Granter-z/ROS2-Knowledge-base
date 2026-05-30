# Fibonacci 示例（现成接口）

用 ROS2 自带的 `example_interfaces.action.Fibonacci` 接口，**不用创建 .action 文件**，直接 import 就能用。

---

## 包结构

```
action_demo/
├── action_demo/
│   ├── fibonacci_server.py    ← 动作服务器
│   └── fibonacci_client.py    ← 动作客户端
├── setup.py
└── package.xml
```

---

## 动作服务器

```python
import time
import rclpy
from rclpy.node import Node
from rclpy.action import ActionServer
from example_interfaces.action import Fibonacci


class FibonacciServer(Node):
    def __init__(self):
        super().__init__('fibonacci_server')
        # 创建动作服务器，监听 'fibonacci' 动作名
        self.action_server = ActionServer(
            self,
            Fibonacci,               # 动作类型
            'fibonacci',             # 动作名
            self.execute_callback    # 执行回调
        )
        self.get_logger().info('动作服务器已启动，等待目标...')

    def execute_callback(self, goal_handle):
        # goal_handle.request.order = 客户端请求计算第几个斐波那契数
        self.get_logger().info(f'收到目标: 计算第 {goal_handle.request.order} 个斐波那契数')

        feedback_msg = Fibonacci.Feedback()  # 创建反馈消息
        sequence = [0, 1]                     # 斐波那契初始值

        for i in range(1, goal_handle.request.order):
            sequence.append(sequence[i] + sequence[i - 1])
            feedback_msg.sequence = sequence
            goal_handle.publish_feedback(feedback_msg)  # 每算一个就发一次反馈
            self.get_logger().info(f'反馈: {feedback_msg.sequence}')
            time.sleep(0.5)  # 模拟耗时计算

        goal_handle.succeed()  # 标记任务成功

        result = Fibonacci.Result()  # 创建结果消息
        result.sequence = sequence
        self.get_logger().info(f'执行完成: {result.sequence}')
        return result  # 返回最终结果


def main(args=None):
    rclpy.init(args=args)
    node = FibonacciServer()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

### 代码解读

| 代码 | 作用 |
|------|------|
| `ActionServer(self, Fibonacci, 'fibonacci', callback)` | 创建动作服务器，等待客户端发目标 |
| `goal_handle.request.order` | 客户端发来的目标参数（要算第几个数） |
| `Fibonacci.Feedback()` | 创建反馈消息对象 |
| `goal_handle.publish_feedback(msg)` | 每算一步就发一次进度给客户端 |
| `goal_handle.succeed()` | 标记任务成功完成 |
| `Fibonacci.Result()` | 创建结果消息对象 |
| `return result` | 返回最终结果给客户端 |

> [!tip] 关键理解
> `execute_callback` 是在**单独的线程**里运行的，不会阻塞 `spin()`。所以可以一边发反馈一边等客户端取消。

---

## 动作客户端

```python
import rclpy
from rclpy.node import Node
from rclpy.action import ActionClient
from example_interfaces.action import Fibonacci


class FibonacciClient(Node):
    def __init__(self):
        super().__init__('fibonacci_client')
        # 创建动作客户端，连接 'fibonacci' 动作
        self.action_client = ActionClient(self, Fibonacci, 'fibonacci')
        self.get_logger().info('动作客户端已启动，等待服务器...')

    def send_goal(self, order):
        goal = Fibonacci.Goal()      # 创建目标对象
        goal.order = order           # 设置参数：要算第几个

        # 等待服务器就绪
        self.action_client.wait_for_server()

        self.get_logger().info(f'发送目标: 计算第 {order} 个斐波那契数')

        # 异步发送目标，附带反馈回调
        future = self.action_client.send_goal_async(
            goal,
            feedback_callback=self.feedback_callback  # 每次收到进度就调用
        )

        # 等待目标被接受（服务器可能拒绝）
        rclpy.spin_until_future_complete(self, future)
        goal_handle = future.result()

        if not goal_handle:
            self.get_logger().error('目标被拒绝')
            return None

        # 等待最终结果
        result_future = goal_handle.get_result_async()
        rclpy.spin_until_future_complete(self, result_future)
        result = result_future.result()

        self.get_logger().info(f'最终结果: {result.result.sequence}')
        return result.result

    def feedback_callback(self, feedback_msg):
        # 每次服务器发来进度反馈就调用
        self.get_logger().info(f'反馈: {feedback_msg.feedback.sequence}')


def main(args=None):
    rclpy.init(args=args)
    node = FibonacciClient()
    node.send_goal(10)    # 发送目标：计算第 10 个斐波那契数
    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

### 代码解读

| 代码 | 作用 |
|------|------|
| `ActionClient(self, Fibonacci, 'fibonacci')` | 创建客户端，连接服务器 |
| `Fibonacci.Goal()` | 创建目标对象 |
| `goal.order = 10` | 设置目标参数 |
| `wait_for_server()` | 等服务器启动 |
| `send_goal_async(goal, feedback_callback=...)` | 异步发送目标 |
| `goal_handle.get_result_async()` | 获取最终结果 |
| `feedback_callback` | 收到进度反馈时自动调用 |

> [!tip] 关键理解
> 客户端发送目标后，会**同时**收到两种返回：
> 1. **反馈（Feedback）** - 执行过程中持续收到
> 2. **结果（Result）** - 任务完成后收到一次

---

## setup.py

```python
entry_points={
    'console_scripts': [
        'fibonacci_server = action_demo.fibonacci_server:main',  # 注册服务器
        'fibonacci_client = action_demo.fibonacci_client:main',  # 注册客户端
    ],
},
```

---

## package.xml

```xml
<depend>rclpy</depend>
<depend>example_interfaces</depend>  <!-- Fibonacci 动作类型 -->
<depend>action_msgs</depend>         <!-- 动作消息基础库 -->
```

---

## 运行

```bash
# 编译
cd ~/ros2_ws
colcon build --packages-select action_demo
source install/setup.bash

# 终端1 - 启动服务器（等待客户端发目标）
ros2 run action_demo fibonacci_server

# 终端2 - 启动客户端（发送目标，等待结果）
ros2 run action_demo fibonacci_client
```

---

## 运行结果

**客户端：**
```
发送目标: 计算第 10 个斐波那契数
反馈: [0, 1, 1]
反馈: [0, 1, 1, 2]
反馈: [0, 1, 1, 2, 3]
...
反馈: [0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55]
最终结果: [0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55]
```

**服务器：**
```
动作服务器已启动，等待目标...
收到目标: 计算第 10 个斐波那契数
反馈: [0, 1, 1]
反馈: [0, 1, 1, 2]
...
执行完成: [0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55]
```

---

## 易错点

| 错误 | 原因 | 解决 |
|------|------|------|
| `AttributeError: 'NoneType'` | 异步调用没等待 | 加 `rclpy.spin_until_future_complete()` |
| `No executable found` | setup.py 没注册 | 检查 `console_scripts` |
| 服务器没响应 | 客户端没等服务器启动 | 加 `wait_for_server()` |

---

## 相关笔记

- [[动作概述]] - 动作基本概念
- [[自定义动作接口]] - 进阶：自己定义 .action 文件
- [[ROS2 常见错误]] - 动作相关错误
