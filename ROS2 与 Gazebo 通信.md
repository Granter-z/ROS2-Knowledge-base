# ROS2 与 Gazebo 通信

Gazebo 和 ROS2 是两个独立系统，通过 `ros_gz_bridge` 桥接通信。

## 架构

```
Gazebo (仿真世界)
    ↓
ros_gz_bridge (桥接器)
    ↓
ROS2 (机器人通信系统)
```

## 安装桥接器

```bash
sudo apt install ros-humble-ros-gz bridge
```

## 桥接器使用

```bash
# 启动桥接器（将 Gazebo 话题映射到 ROS2）
ros2 run ros_gz_bridge parameter_bridge

# 手动桥接单个话题
ros2 run ros_gz_bridge parameter_bridge /model/vehicle_blue/cmd_vel@geometry_msgs/msg/Twist@gz.msgs.Twist
ros2 run ros_gz_bridge parameter_bridge /model/vehicle_blue/odometry@nav_msgs/msg/Odometry@gz.msgs.Odometry
```

## 常用桥接话题

| Gazebo 话题 | ROS2 话题 | 消息类型 |
|------------|----------|---------|
| `/model/*/cmd_vel` | `/model/*/cmd_vel` | `geometry_msgs/Twist` |
| `/model/*/odometry` | `/model/*/odometry` | `nav_msgs/Odometry` |
| `/model/*/lidar` | `/model/*/lidar` | `sensor_msgs/LaserScan` |
| `/model/*/camera/image` | `/model/*/camera/image` | `sensor_msgs/Image` |

## ros_gz 包列表

```bash
ros2 pkg list | grep ros_gz
```

| 包名 | 用途 |
|------|------|
| `ros_gz` | 基础桥接工具 |
| `ros_gz_bridge` | 话题桥接 |
| `ros_gz_sim` | Gazebo 仿真集成 |
| `ros_gz_image` | 图像桥接 |
| `ros_gz_interfaces` | 自定义消息接口 |

## Gazebo 启动 ROS2 节点

```bash
# 在 Gazebo 中启动 ROS2 节点
gz sim -r your_world.sdf
```

同时在另一个终端启动桥接器：

```bash
ros2 run ros_gz_bridge parameter_bridge
```

## 常见问题

1. **话题看不到**：检查桥接器是否启动
2. **消息类型不匹配**：确认 Gazebo 和 ROS2 的消息类型
3. **延迟**：桥接器本身有少量延迟

## 相关概念

- [[Gz Gazebo Harmonic 仿真环境]] - Gazebo 基础
- [[ROS2 话题]] - ROS2 通信机制
- [[机器人控制 - cmd_vel]] - 控制机器人
- [[Odometry 里程计]] - 机器人状态
