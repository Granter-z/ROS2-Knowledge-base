# ros_gz_sim_demos 官方示例集

ROS2 Humble 自带的 Gazebo 仿真演示包，共 19 个。

## 安装

```bash
sudo apt install ros-humble-ros-gz-sim-demos
```

## 使用方式

```bash
# 设置 Gazebo 版本（Fortress）
export GZ_VERSION=fortress

# 启动某个 demo
ros2 launch ros_gz_sim_demos <demo_name>.launch.py
```

## Demo 列表

| Demo | 话题 | 消息类型 | 说明 |
|------|------|---------|------|
| air_pressure | `/air_pressure` | `sensor_msgs/FluidPressure` | 气压计 |
| battery | `/battery/state` | `sensor_msgs/BatteryState` | 电池状态 |
| camera | `/camera/image` | `sensor_msgs/Image` | RGB 相机 |
| depth_camera | `/depth_camera/depth_image` | `sensor_msgs/Image` | 深度相机 |
| diff_drive | `/cmd_vel` `/odom` | `Twist` `Odometry` | 差速驱动 |
| gpu_lidar | `/lidar` | `sensor_msgs/LaserScan` | GPU 激光雷达 |
| gpu_lidar_bridge | `/lidar` | `sensor_msgs/LaserScan` | 激光雷达桥接 |
| image_bridge | `/camera/image` | `sensor_msgs/Image` | 图像桥接 |
| imu | `/imu` | `sensor_msgs/Imu` | IMU 惯性测量 |
| joint_states | `/joint_states` | `sensor_msgs/JointState` | 关节状态 |
| magnetometer | `/magnetic_field` | `sensor_msgs/MagneticField` | 磁力计 |
| navsat | `/fix` | `sensor_msgs/NavSatFix` | GPS 导航 |
| navsat_gpsfix | `/gps/fix` | `sensor_msgs/NavSatFix` | GPS 修正 |
| rgbd_camera | `/rgbd_camera/image` `/rgbd_camera/depth_image` | `Image` | RGBD 相机 |
| rgbd_camera_bridge | `/rgbd_camera/image` | `sensor_msgs/Image` | RGBD 桥接 |
| robot_description_publisher | `/robot_description` | `std_msgs/String` | URDF 发布 |
| sdf_parser | - | - | SDF 解析 |
| tf_bridge | `/tf` | `tf2_msgs/TFMessage` | TF 桥接 |
| triggered_camera | `/triggered_camera/image` | `sensor_msgs/Image` | 触发式相机 |

## 启动参数

```bash
# 不启动 RViz
ros2 launch ros_gz_sim_demos camera.launch.py rviz:=false

# 自定义世界文件
ros2 launch ros_gz_sim_demos gpu_lidar.launch.py gz_args:="-r your_world.sdf"
```

## 桥接器启动

```bash
# 手动启动桥接器
ros2 run ros_gz_bridge parameter_bridge \
  /scan@sensor_msgs/msg/LaserScan@gz.msgs.LaserScan \
  /odom@nav_msgs/msg/Odometry@gz.msgs.Odometry \
  /cmd_vel@geometry_msgs/msg/Twist@gz.msgs.Twist
```

## 常见问题

| 问题 | 解决方案 |
|------|---------|
| `Failed to create a bridge` | 检查 Gazebo 话题是否存在 |
| `NV-GLX missing` | NVIDIA 显示扩展警告，通常不影响功能 |
| 模型下载失败 | 检查网络代理是否放行 fuel.gazebosim.org |
| 话题名不匹配 | 用 `--ros-args -r /old:=/new` 重命名 |

## 相关笔记

- [[Gz Gazebo Harmonic 仿真环境]] - Gazebo 基础
- [[ROS2 与 Gazebo 通信]] - 桥接器原理
- [[机器人控制 - cmd_vel]] - 控制机器人
- [[Odometry 里程计]] - 里程计数据
