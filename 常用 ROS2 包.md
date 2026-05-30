# 常用 ROS2 包

## 标准消息包（std_msgs）
最基础的消息类型，几乎每个包都会用到。
```python
from std_msgs.msg import String, Int32, Float64, Bool, Header
```
```xml
<depend>std_msgs</depend>
```

| 消息类型 | 用途 |
|----------|------|
| String | 字符串 |
| Int32, Int64 | 整数 |
| Float32, Float64 | 浮点数 |
| Bool | 布尔值 |
| Header | 带时间戳的消息头 |

---

## 接口包（example_interfaces）
包含常用的服务和动作定义。
```python
from example_interfaces.srv import AddTwoInts
from example_interfaces.action import Fibonacci
```
```xml
<depend>example_interfaces</depend>
```

---

## 几何消息包（geometry_msgs）
机器人几何相关消息。
```python
from geometry_msgs.msg import Twist, Pose, Point, TransformStamped
```
```xml
<depend>geometry_msgs</depend>
```

| 消息类型 | 用途 |
|----------|------|
| Twist | 速度指令（线速度+角速度） |
| Pose | 位置+姿态 |
| Point | 三维坐标点 |
| TransformStamped | 带时间戳的变换 |

---

## 传感器消息包（sensor_msgs）
传感器数据相关消息。
```python
from sensor_msgs.msg import Image, LaserScan, Imu, PointCloud2
```
```xml
<depend>sensor_msgs</depend>
```

| 消息类型 | 用途 |
|----------|------|
| Image | 摄像头图像 |
| LaserScan | 激光雷达扫描数据 |
| Imu | 惯性测量单元数据 |
| PointCloud2 | 点云数据 |

---

## TF2 包（tf2_ros）
坐标变换相关。
```python
from tf2_ros import TransformBroadcaster, Buffer, TransformListener
```
```xml
<depend>tf2_ros</depend>
```

---

## 导航包（nav_msgs）
导航相关消息。
```python
from nav_msgs.msg import Odometry, Path, OccupancyGrid
```
```xml
<depend>nav_msgs</depend>
```

| 消息类型 | 用途 |
|----------|------|
| Odometry | 里程计数据 |
| Path | 路径 |
| OccupancyGrid | 栅格地图 |

---

## Launch 相关
```python
from launch import LaunchDescription
from launch_ros.actions import Node
```
```xml
<depend>launch</depend>
<depend>launch_ros</depend>
```

---

## 机器人描述包（robot_state_publisher）
发布机器人 URDF 模型到 TF。
```xml
<depend>robot_state_publisher</depend>
```

---

## 判断是否需要声明

| import 的来源 | 要声明吗 |
|---------------|----------|
| `import sys`（Python 自带） | ❌ 不用 |
| `from std_msgs.msg import String` | ✅ 要 |
| `from geometry_msgs.msg import Twist` | ✅ 要 |
| `from example_interfaces.srv import AddTwoInts` | ✅ 要 |

**简单记**：`from xxx.msg` 或 `from xxx.srv` 或 `from xxx.action` → 要声明

---

## 相关概念
- [[ROS2 常见错误]] - 忘记声明依赖
- [[ROS2 节点]] - 节点通信
- [[发布-订阅模式]] - 消息类型使用
