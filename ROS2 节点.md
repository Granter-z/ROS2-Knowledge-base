# ROS2 节点

节点是 ROS2 中最基本的执行单元，每个节点负责一个独立的功能。

## 创建节点
```python
import rclpy
from rclpy.node import Node

class MyNode(Node):
    def __init__(self):
        super().__init__('my_node_name')
        self.get_logger().info('节点已启动')

def main():
    rclpy.init()
    node = MyNode()
    rclpy.spin(node)
    rclpy.shutdown()
```

## 节点生命周期
1. 创建节点
2. 初始化（构造函数）
3. 运行（spin）
4. 关闭（shutdown）

## 常用方法
- `get_logger()` - 获取日志记录器
- `get_name()` - 获取节点名称
- `get_namespace()` - 获取节点命名空间
- `declare_parameter()` - 声明参数
- `get_parameter()` - 获取参数值

## 相关概念
- [[ROS2 话题]] - 节点通过话题通信
- [[ROS2 服务/服务概述|服务概述]] - 节点通过服务通信
- [[ROS2 参数]] - 节点配置参数
- [[ROS2 Launch 文件]] - 启动多个节点
