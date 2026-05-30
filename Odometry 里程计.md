# Odometry 里程计

Odometry（里程计）提供机器人相对于起始位置的估计状态，包括位置、速度和姿态。

## 话题

```
/model/vehicle_blue/odometry
```

## 消息类型

```
nav_msgs/Odometry
```

## 消息结构

```python
from nav_msgs.msg import Odometry

# 位置
msg.pose.pose.position.x
msg.pose.pose.position.y
msg.pose.pose.position.z

# 姿态（四元数）
msg.pose.pose.orientation.x
msg.pose.pose.orientation.y
msg.pose.pose.orientation.z
msg.pose.pose.orientation.w

# 线速度
msg.twist.twist.linear.x
msg.twist.twist.linear.y
msg.twist.twist.linear.z

# 角速度
msg.twist.twist.angular.x
msg.twist.twist.angular.y
msg.twist.twist.angular.z
```

## 订阅示例

```python
import rclpy
from rclpy.node import Node
from nav_msgs.msg import Odometry

class OdomNode(Node):
    def __init__(self):
        super().__init__('odom_node')
        self.subscription = self.create_subscription(
            Odometry,
            '/model/vehicle_blue/odometry',
            self.odom_callback,
            10
        )

    def odom_callback(self, msg):
        x = msg.pose.pose.position.x
        y = msg.pose.pose.position.y
        self.get_logger().info(f'位置: x={x:.2f}, y={y:.2f}')
```

## 距离计算

从起点到当前位置的距离：

```python
import math

def calculate_distance(x0, y0, x1, y1):
    return math.sqrt((x1 - x0)**2 + (y1 - y0)**2)
```

## 里程计误差

- 里程计是**估计值**，不是真实值
- 存在累积误差
- 需要其他传感器（激光雷达、视觉）校正

## 里程计频率

Gazebo 中里程计默认 1Hz，可能导致控制误差。可以通过 Gazebo 插件配置提高频率。

## 相关概念

- [[机器人控制 - cmd_vel]] - 控制机器人运动
- [[四元数与 Yaw 角]] - 获取朝向
- [[闭环控制]] - 基于里程计的精确控制
