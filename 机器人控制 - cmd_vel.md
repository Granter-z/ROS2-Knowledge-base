# 机器人控制 - cmd_vel

`cmd_vel` 是控制机器人运动的标准话题，使用 `geometry_msgs/Twist` 消息。

## 话题结构

```
/model/vehicle_blue/cmd_vel
```

## Twist 消息

```python
from geometry_msgs.msg import Twist

msg = Twist()
msg.linear.x = 0.5    # 前进速度 (m/s)
msg.linear.y = 0.0    # 横移速度
msg.linear.z = 0.0    # 上升速度
msg.angular.x = 0.0   # 滚转
msg.angular.y = 0.0   # 俯仰
msg.angular.z = 0.5   # 转向速度 (rad/s)
```

## 控制示例

### 手动控制

```bash
ros2 topic pub /model/vehicle_blue/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.5}, angular: {z: 0.0}}"
```

### 节点控制

```python
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist

class MoveNode(Node):
    def __init__(self):
        super().__init__('move_node')
        self.publisher_ = self.create_publisher(Twist, '/model/vehicle_blue/cmd_vel', 10)
        timer_period = 0.1
        self.timer = self.create_timer(timer_period, self.timer_callback)
        self.count = 0

    def timer_callback(self):
        msg = Twist()
        msg.linear.x = 0.5
        msg.angular.z = 0.0
        self.publisher_.publish(msg)
```

## 运动方向

| 速度分量 | 正值 | 负值 |
|---------|------|------|
| `linear.x` | 前进 | 后退 |
| `linear.y` | 左移 | 右移 |
| `angular.z` | 左转 | 右转 |

## 常用速度值

| 场景 | linear.x | angular.z |
|------|----------|-----------|
| 慢速移动 | 0.2 | 0.0 |
| 正常移动 | 0.5 | 0.0 |
| 快速移动 | 1.0 | 0.0 |
| 原地左转 | 0.0 | 0.5 |
| 原地右转 | 0.0 | -0.5 |
| 弧线左转 | 0.5 | 0.3 |
| 弧线右转 | 0.5 | -0.3 |
| 停止 | 0.0 | 0.0 |

## 控制模式

### 开环控制

```
设定速度 → 等待固定时间 → 停止
```

缺点：不知道机器人实际位置。

### 闭环控制

```
读取位置 → 计算误差 → 调整速度 → 达到目标
```

优点：精确控制。

## 相关概念

- [[Odometry 里程计]] - 获取机器人位置
- [[四元数与 Yaw 角]] - 获取机器人朝向
- [[闭环控制]] - 精确位置控制
- [[状态机]] - 任务管理
