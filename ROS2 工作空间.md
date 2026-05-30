# ROS2 工作空间

工作空间是 ROS2 开发的组织方式，用于管理多个功能包。

## 工作空间结构
```
ros2_ws/
├── src/          # 源代码目录
│   ├── package1/
│   ├── package2/
│   └── package3/
├── build/        # 构建文件（自动生成）
├── install/      # 安装文件（自动生成）
└── log/          # 日志文件（自动生成）
```

## 创建工作空间
```bash
# 创建目录
mkdir -p ~/ros2_ws/src

# 进入工作空间
cd ~/ros2_ws

# 添加功能包到 src
cd src
ros2 pkg create --build-type ament_cmake my_package

# 构建工作空间
cd ~/ros2_ws
colcon build

# Source 环境
source install/setup.bash
```

## 多工作空间
```bash
# Source 多个工作空间
source ~/ws1/install/setup.bash
source ~/ws2/install/setup.bash

# 覆盖（后 source 的优先级更高）
```

## 环境变量
- `AMENT_PREFIX_PATH` - 包搜索路径
- `COLCON_PREFIX_PATH` - 构建路径
- `ROS_PACKAGE_PATH` - 包路径

## 工作空间叠加
```bash
# 底层工作空间
source /opt/ros/humble/setup.bash

# 叠加自己的工作空间
source ~/ros2_ws/install/setup.bash
```

## 最佳实践
1. 每个项目一个工作空间
2. 使用 .bashrc 自动 source
3. 定期清理 build 和 log 目录
4. 使用 colcon build --symlink-install 加速开发

## 相关概念
- [[创建 ROS2 包]] - 在工作空间中创建包
- [[colcon 构建系统]] - 构建工具
- [[ROS2 常用命令]] - 工作空间相关命令
