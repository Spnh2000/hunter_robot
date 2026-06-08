# Hunter Robot Simulation — ROS 2 Jazzy + Gazebo Harmonic

URDF description and Gazebo Harmonic simulation for the **AgileX Hunter V2** — an Ackermann-steered
mobile robot — running on **ROS 2 Jazzy Jalisco** with `ros2_control` and `tricycle_controller`.

> **Note:** This repository is a migration of the original
> [LCAS/hunter_robot](https://github.com/LCAS/hunter_robot) (ROS 2 Humble + Gazebo Classic)
> to **ROS 2 Jazzy + Gazebo Harmonic (gz-sim 8, DARTsim)**.
> See [MIGRATION_GUIDE.md](MIGRATION_GUIDE.md) for the full list of changes.

Official robot: [AgileX Hunter V2](https://global.agilex.ai/products/hunter-2-0)

---

## Features

- Ackermann steering simulated via `tricycle_controller/TricycleController`
- Full `ros2_control` integration with `gz_ros2_control/GazeboSimSystem` hardware plugin
- URDF with simple-primitive collision geometry (DARTsim-compatible)
- Mimic joints (`rear_right_wheel`, `front_right_steering`) driven by gz_ros2_control P-controller
- Gazebo Harmonic Ogre2 materials (explicit `<gazebo reference>` colour blocks)
- RViz2 visualisation launch

---

## Prerequisites

| Component | Version |
|-----------|---------|
| OS | Ubuntu 24.04 LTS (Noble) |
| ROS 2 | Jazzy Jalisco |
| Gazebo | Harmonic (gz-sim 8) |
| Kernel tested | 6.x |

### System dependencies

```bash
sudo apt update
sudo apt install \
  ros-jazzy-ros-gz \
  ros-jazzy-gz-ros2-control \
  ros-jazzy-ros2-control \
  ros-jazzy-ros2-controllers \
  ros-jazzy-tricycle-controller \
  ros-jazzy-teleop-twist-keyboard \
  ros-jazzy-robot-state-publisher \
  ros-jazzy-rviz2 \
  ros-jazzy-xacro
```

---

## Installation

```bash
# 1. Create (or navigate to) your colcon workspace
mkdir -p ~/ros2_ws/src && cd ~/ros2_ws/src

# 2. Clone
git clone https://github.com/Spnh2000/hunter_robot.git

# 3. Install remaining rosdep dependencies
cd ~/ros2_ws
rosdep update
rosdep install --from-paths src --ignore-src -r -y

# 4. Build
colcon build --symlink-install
source install/setup.bash
```

---

## Packages

| Package | Contents |
|---------|----------|
| `hunter_description` | URDF/XACRO, ros2_control config, RViz2 launch |
| `hunter_gazebo` | Gazebo Harmonic launch files, clock bridge |

---

## Usage

### Visualise in RViz2 (no simulation)

```bash
ros2 launch hunter_description robot_view.launch.py
```

### Simulate in Gazebo Harmonic

Both launch files are equivalent and start Gazebo Harmonic + RViz2:

```bash
ros2 launch hunter_gazebo launch_gz_sim.launch.py
# or
ros2 launch hunter_gazebo launch_sim.launch.py
```

Optional launch arguments:

```bash
# Custom world SDF or verbosity level
ros2 launch hunter_gazebo launch_gz_sim.launch.py gz_args:="-r -v 4 my_world.sdf"
```

After launch, verify controllers are active:

```bash
ros2 control list_controllers
```

Expected output:
```
joint_state_broadcaster[joint_state_broadcaster/JointStateBroadcaster] active
ackermann_like_controller[tricycle_controller/TricycleController]       active
```

### Teleop control

> **Important:** Jazzy's `tricycle_controller` always subscribes to `TwistStamped`.
> You must pass `-p stamped:=true` and `-p use_sim_time:=true`.

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard \
  --ros-args \
  -p stamped:=true \
  -p use_sim_time:=true \
  --remap cmd_vel:=/ackermann_like_controller/cmd_vel
```

| Key | Action |
|-----|--------|
| `i` | Forward |
| `,` | Backward |
| `j` | Turn left |
| `l` | Turn right |
| `k` | Stop |
| `u/o/m/.` | Diagonal movement |

---

## Controller Configuration

[`hunter_description/config/ackermann_like_controller.yaml`](hunter_description/config/ackermann_like_controller.yaml)

Key parameters:

| Parameter | Value | Notes |
|-----------|-------|-------|
| `update_rate` | 1000 Hz | Matches Gazebo Harmonic default physics step |
| `traction_joint_name` | `rear_left_wheel_joint` | Driven wheel; right rear is mimic |
| `steering_joint_name` | `front_left_steering_joint` | Commanded steering; right is mimic |
| `wheel_radius` | 0.165 m | |
| `wheelbase` | 0.65 m | |
| `cmd_vel_timeout` | 500 ms | Robot stops if no command received |

---

## Known Log Warnings (non-fatal)

| Warning | Cause | Impact |
|---------|-------|--------|
| `Attempting to create mimic constraint ... not supported` | DARTsim rejects URDF-level mimic physics constraints | None — gz_ros2_control handles mimic via its own P-controller |
| `QML: Binding loop detected` | Qt/QML GUI cosmetic issue | None |

---

## Robot Specifications

| Parameter | Value |
|-----------|-------|
| Type | Ackermann-steered 4-wheel |
| Drive | Rear-wheel drive (2-wheel, mimic) |
| Steering | Front-wheel (2-wheel Ackermann, mimic) |
| Wheel radius | 0.165 m |
| Wheelbase | 0.65 m |
| Track width | 0.585 m |
| Max steer angle | ±0.461 rad (~26.4°) |

---

## References

- [gz_ros2_control](https://github.com/ros-controls/gz_ros2_control)
- [ros2_controllers / tricycle_controller](https://github.com/ros-controls/ros2_controllers/tree/master/tricycle_controller)
- [ros_gz (ros_gz_bridge, ros_gz_sim)](https://github.com/gazebosim/ros_gz)
- [ros2_control Getting Started — Jazzy](https://control.ros.org/jazzy/doc/getting_started/getting_started.html)
- [AgileX Hunter V2 reference URDF](https://github.com/agilexrobotics/ugv_gazebo_sim/blob/master/hunter/hunter2_base/urdf/hunter2_base_gazebo.xacro)
- Original Humble repository: [LCAS/hunter_robot](https://github.com/LCAS/hunter_robot)

---

## License

Apache License 2.0 — see [LICENSE](LICENSE).

Original authors: Ibrahim Hroob (LCAS, University of Lincoln), Hariharan Arunachalam.
