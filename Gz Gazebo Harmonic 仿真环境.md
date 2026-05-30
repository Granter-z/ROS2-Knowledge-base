# Gz Gazebo Harmonic 仿真环境

Gazebo 是机器人仿真平台，Harmonic 是新一代版本（Gz 8.x），替代旧版 Gazebo Classic。

## 安装

```bash
# 添加仓库
sudo wget https://packages.osrfoundation.org/gazebo.gpg -O /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] http://packages.osrfoundation.org/gazebo/ubuntu-stable $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/gazebo-stable.list

# 安装
sudo apt update
sudo apt install gz-harmonic
```

## 基本命令

| 命令 | 说明 |
|------|------|
| `gz sim` | 启动仿真 |
| `gz sim shapes.sdf` | 带示例世界启动 |
| `gz sim -s` | 只运行服务端（无界面） |
| `gz sim -g` | 只运行客户端（GUI） |
| `gz topic -l` | 列出所有话题 |
| `gz topic -i /topic_name` | 查看话题信息 |
| `gz topic -e /topic_name` | 监听话题数据 |

## 新旧版本对照

| Gazebo Classic | Gz Gazebo Harmonic |
|----------------|-------------------|
| `gazebo` | `gz sim` |
| `gzclient` | `gz sim -g` |
| `gzserver` | `gz sim -s` |
| `ign` | `gz` |

## Gazebo 话题 vs ROS2 话题

Gazebo 内部有自己的通信系统（基于 Protobuf），和 ROS2 话题是独立的。通过 `ros_gz_bridge` 桥接。

## SDF 文件

Gazebo 使用 SDF（Simulation Description Format）描述机器人和世界：

```xml
<?xml version="1.0" ?>
<sdf version="1.9">
  <world name="default">
    <model name="vehicle">
      <link name="chassis">
        <visual name="visual">
          <geometry><box><size>1 0.5 0.3</size></box></geometry>
        </visual>
        <collision name="collision">
          <geometry><box><size>1 0.5 0.3</size></box></geometry>
        </collision>
        <pose>0 0 0.15 0 0 0</pose>
      </link>
      <link name="wheel_fl">
        <visual name="visual">
          <geometry><cylinder><radius>0.1</radius><length>0.05</length></cylinder></geometry>
        </visual>
        <pose>0.4 0.35 0.1 1.5708 0 0</pose>
      </link>
    </model>
  </world>
</sdf>
```

## 相关概念

- [[ROS2 与 Gazebo 通信]] - 通过桥接器连接 Gazebo 和 ROS2
- [[ROS2 话题]] - ROS2 的通信机制
- [[机器人控制 - cmd_vel]] - 控制机器人运动
- [[Odometry 里程计]] - 机器人状态反馈
