# 四元数与 Yaw 角

机器人姿态用四元数表示，但人类更习惯用欧拉角（Roll/Pitch/Yaw）。

## 四元数

```
orientation.x
orientation.y
orientation.z
orientation.w
```

四元数避免了欧拉角的万向锁问题，但不直观。

## 欧拉角

| 角度 | 说明 | 范围 |
|------|------|------|
| Roll | 滚转（绕X轴） | -180° ~ 180° |
| Pitch | 俯仰（绕Y轴） | -180° ~ 180° |
| Yaw | 偏航（绕Z轴） | -180° ~ 180° |

对于地面机器人，通常只关心 **Yaw**。

## 转换代码

```python
from tf_transformations import euler_from_quaternion

def get_yaw(orientation):
    euler = euler_from_quaternion([
        orientation.x,
        orientation.y,
        orientation.z,
        orientation.w
    ])
    return euler[2]  # Yaw 角

def radians_to_degrees(radians):
    return math.degrees(radians)
```

## 角度范围

| 表示方式 | 范围 |
|---------|------|
| 弧度 | -π ~ π |
| 度数 | -180° ~ 180° |

## Angle Wrapping（角度环绕）

当角度从 179° 变到 -179° 时，实际只转了 2°，但直接相减会得到 358°。

### 计算角度差

```python
import math

def angle_difference(target, current):
    diff = target - current
    # 归一化到 -π ~ π
    while diff > math.pi:
        diff -= 2 * math.pi
    while diff < -math.pi:
        diff += 2 * math.pi
    return diff
```

### 示例

```python
# 直接相减（错误）
diff = -179 - 179  # = -358° (错误)

# 正确方法
diff = angle_difference(math.radians(-179), math.radians(179))
# = -0.035 rad ≈ -2° (正确)
```

## 机器人状态

完整的机器人状态包括：

```
x     - 位置
y     - 位置
yaw   - 朝向
```

## 相关概念

- [[Odometry 里程计]] - 获取机器人状态
- [[闭环控制]] - 基于位置和朝向的控制
- [[状态机]] - 任务管理
