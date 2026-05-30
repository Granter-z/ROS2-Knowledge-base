# ROS2 Launch 文件

## 什么是 Launch 文件？

简单说：**一个启动多个节点的"一键脚本"。**

假设你的机器人有 3 个节点要同时跑：
```bash
ros2 run my_package camera_node      # 终端1 - 摄像头
ros2 run my_package motor_node       # 终端2 - 电机
ros2 run my_package controller_node  # 终端3 - 控制器
```
每次都要开 3 个终端，很麻烦。

用 launch 文件，**一行命令全搞定**：
```bash
ros2 launch my_package robot.launch.py
```

---

## 它能做什么？

1. 同时启动多个节点
2. 给节点设置参数（比如频率、端口号）
3. 重命名话题（remapping）
4. 条件启动（比如只在仿真时启动某些节点）
5. 包含其他 launch 文件（组合嵌套）

---

## 文件放在哪？

```
my_package/
├── launch/
│   └── robot.launch.py    ← launch 文件放这里
├── my_package/
│   └── my_node.py
└── setup.py
```

## Python Launch 文件
```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        Node(
            package='my_package',
            executable='my_node',
            name='my_node',
            output='screen',
            parameters=[
                {'parameter_name': 'value'}
            ],
            remappings=[
                ('/old_topic', '/new_topic')
            ]
        ),
        Node(
            package='turtlesim',
            executable='turtlesim_node',
            name='sim'
        ),
    ])
```

## YAML Launch 文件
```yaml
launch:
- node:
    package: "my_package"
    executable: "my_node"
    name: "my_node"
    output: "screen"
    parameters:
    - parameter_name: "value"
    remappings:
    - /old_topic: /new_topic
```

## XML Launch 文件
```xml
<launch>
  <node pkg="my_package" exec="my_node" name="my_node" output="screen">
    <param name="parameter_name" value="value"/>
    <remap from="/old_topic" to="/new_topic"/>
  </node>
</launch>
```

## 包含其他 Launch 文件
```python
from launch.actions import IncludeLaunchDescription
from launch.launch_description_sources import PythonLaunchDescriptionSource

IncludeLaunchDescription(
    PythonLaunchDescriptionSource([
        get_package_share_directory('other_package'),
        '/launch/other_launch.py'
    ])
)
```

## 条件启动
```python
from launch.conditions import IfCondition
from launch.substitutions import LaunchConfiguration

Node(
    package='my_package',
    executable='my_node',
    condition=IfCondition(LaunchConfiguration('use_node'))
)
```

## 加载 YAML 参数文件
```python
import os
from ament_index_python.packages import get_package_share_directory

def generate_launch_description():
    config_dir = os.path.join(
        get_package_share_directory('my_package'), 'config')
    param_file = os.path.join(config_dir, 'params.yaml')

    return LaunchDescription([
        Node(
            package='my_package',
            executable='my_node',
            name='my_node',
            parameters=[param_file]  # 绝对路径！
        )
    ])
```

> ⚠️ **相对路径陷阱**：`parameters=['config/params.yaml']` 会相对于当前工作目录解析，而不是包的 share 目录。必须用 `get_package_share_directory()` 拼出绝对路径。

## 运行 Launch 文件
```bash
# 运行 Python launch 文件
ros2 launch my_package my_launch.py

# 运行 YAML launch 文件
ros2 launch my_package my_launch.yaml

# 传递参数
ros2 launch my_package my_launch.py use_node:=true
```

## 相关概念
- [[ROS2 节点]] - 节点配置
- [[ROS2 参数]] - 参数设置
- [[创建 ROS2 包]] - 包结构
- [[ROS2 常用命令]] - 启动命令
