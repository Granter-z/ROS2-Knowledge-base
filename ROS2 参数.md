# ROS2 参数

参数用于在运行时配置节点的行为，无需修改代码。

## 声明参数
```python
# 在节点构造函数中
self.declare_parameter('parameter_name', 'default_value')
self.declare_parameter('width', 640)
self.declare_parameter('height', 480)
```

## 获取参数
```python
# 获取单个参数
width = self.get_parameter('width').value

# 获取多个参数
params = self.get_parameters(['width', 'height'])
```

## 设置参数
```python
from rcl_interfaces.msg import Parameter

param = Parameter()
param.name = 'width'
param.value.type = Parameter.Type.INTEGER
param.value.integer_value = 1280
self.set_parameters([param])
```

## 参数回调
```python
def parameter_callback(self, params):
    for param in params:
        if param.name == 'width':
            self.width = param.value
    return SetParametersResult(successful=True)

self.add_on_set_parameters_callback(self.parameter_callback)
```

## 命令行设置参数
```bash
# 运行时设置参数
ros2 run my_package my_node --ros-args -p width:=1280

# 查看参数
ros2 param list
ros2 param get /my_node width
```

## 参数类型
- **bool** - 布尔值
- **int** - 整数
- **double** - 浮点数
- **string** - 字符串
- **byte_array** - 字节数组
- **bool_array** - 布尔数组
- **int_array** - 整数数组
- **double_array** - 浮点数组
- **string_array** - 字符串数组

## YAML 配置文件

### 文件格式
```yaml
param_node:
  ros__parameters:
    speed: 10.0
    width: 640
```

| YAML 内容         | 含义       |
| --------------- | -------- |
| param_node      | 节点名      |
| ros__parameters | ROS2 参数区 |
| speed           | 参数名      |
| 10.0            | 参数值      |

### 通过 Launch 文件加载 YAML
```python
import os
from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    config_dir = os.path.join(
        get_package_share_directory('my_package'), 'config')
    param_file = os.path.join(config_dir, 'params.yaml')

    return LaunchDescription([
        Node(
            package='my_package',
            executable='my_node',
            name='my_node',
            parameters=[param_file]  # 加载 YAML 文件
        )
    ])
```

> ⚠️ **必须用绝对路径**：launch 文件中的 parameters 如果用相对路径，会相对于当前工作目录解析，而不是包目录，导致找不到文件。

### 参数优先级
```
命令行 > Launch 文件 > YAML 文件 > 代码默认值
```

## 相关概念
- [[ROS2 节点]] - 参数依附于节点
- [[ROS2 常用命令]] - 参数管理命令
- [[ROS2 Launch 文件]] - 在启动文件中设置参数
