# ROS2 通信接口（Interface）

通信接口定义了"消息长什么样"——规定了消息里有什么字段、什么类型。

---

## 打个比方

发短信有固定格式：
```
发件人: xxx
收件人: xxx
内容: xxx
```
这个格式就是"接口"——规定了消息的结构。

---

## 三种接口文件

| 文件类型 | 用途 | 后缀 | 例子 |
|----------|------|------|------|
| 消息 | 话题数据 | `.msg` | `String.msg` |
| 服务 | 请求/响应 | `.srv` | `AddTwoInts.srv` |
| 动作 | 目标/结果/反馈 | `.action` | `Fibonacci.action` |

---

## 用现成的 vs 自己定义

| | 用现成的 | 自己定义 |
|--|--|--|
| 场景 | 学习、常用消息 | 特殊需求 |
| 步骤 | 直接 import | 创建文件 → 配置 → 编译 → import |
| 例子 | `from std_msgs.msg import String` | 自定义 Student.msg |

---

## 用现成接口（直接 import）

```python
from std_msgs.msg import String              # .msg
from example_interfaces.srv import AddTwoInts  # .srv
from example_interfaces.action import Fibonacci # .action
```

---

## 自己定义接口（多几步）

### 1. 创建接口文件

```
my_package/
├── msg/
│   └── Student.msg      # 自定义消息
├── srv/
│   └── GetGrade.srv     # 自定义服务
├── action/
│   └── Move.action      # 自定义动作
└── ...
```

**Student.msg 内容：**
```
string name
int32 age
float64 score
```

### 2. 改 CMakeLists.txt

```cmake
find_package(rosidl_default_generators REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/Student.msg"
  "srv/GetGrade.srv"
  "action/Move.action"
  DEPENDENCIES std_msgs
)
```

### 3. 改 package.xml

```xml
<buildtool_depend>rosidl_default_generators</buildtool_depend>
<exec_depend>rosidl_default_runtime</exec_depend>
<member_of_group>rosidl_interface_packages</member_of_group>
<depend>std_msgs</depend>
```

### 4. 编译

```bash
cd ~/ros2_ws
colcon build --packages-select my_package
source install/setup.bash
```

### 5. 代码里 import

```python
from my_package.msg import Student
from my_package.srv import GetGrade
from my_package.action import Move
```

### 6. 直接用

```python
msg = Student()
msg.name = "张三"
msg.age = 20
msg.score = 95.5
```

---

## .msg 文件格式

```
# 字段类型 字段名
string name
int32 age
float64 score
bool is_active
```

---

## .srv 文件格式

```
# 请求字段
string student_name
---
# 响应字段
float64 score
string grade
```

---

## .action 文件格式

```
# 目标（Goal）
float64 target_x
float64 target_y
---
# 结果（Result）
bool success
string message
---
# 反馈（Feedback）
float64 progress
```

---

## 常见字段类型

| 类型 | 说明 |
|------|------|
| `bool` | 布尔值 |
| `int8, int16, int32, int64` | 整数 |
| `float32, float64` | 浮点数 |
| `string` | 字符串 |
| `byte` | 字节 |

---

## 相关概念

- [[ROS2 话题]] - 使用 .msg 接口
- [[ROS2 服务/服务概述|服务概述]] - 使用 .srv 接口
- [[ROS2 动作]] - 使用 .action 接口
- [[ROS2 常见错误]] - 接口相关错误
