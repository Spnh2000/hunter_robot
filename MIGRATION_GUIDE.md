# Migration Guide: ROS 2 Humble + Gazebo Classic → ROS 2 Jazzy + Gazebo Harmonic

This document records every file change made and every bug encountered during the migration of
`hunter_robot` from ROS 2 Humble + Gazebo Classic to ROS 2 Jazzy + Gazebo Harmonic (gz-sim 8,
DARTsim physics, Ogre2 renderer).

---

## Summary of Breaking Changes (Humble → Jazzy)

| Area | Humble / Classic | Jazzy / Harmonic |
|------|-----------------|-----------------|
| Gazebo package | `gazebo_ros`, `gazebo_ros2_control` | `ros_gz_sim`, `ros_gz_bridge`, `gz_ros2_control` |
| ros2_control hardware plugin | `gazebo_ros2_control/GazeboSystem` | `gz_ros2_control/GazeboSimSystem` |
| Gazebo sim plugin | `libgazebo_ros2_control.so` | `libgz_ros2_control-system.so` |
| xacro path substitution in plugin config | `$(find-pkg-share pkg)` | `$(find pkg)` (xacro-style) |
| Spawn node | `gazebo_ros/spawn_entity.py` | `ros_gz_sim create` |
| Physics engine | ODE | DARTsim |
| Renderer | Ogre 1 | Ogre 2 |
| `tricycle_controller` stamped velocity | `use_stamped_vel: false` accepted | Always uses `TwistStamped`; parameter removed |
| Mimic joint physics | ODE handles `<mimic>` constraints | DARTsim rejects them; gz_ros2_control P-controller used instead |
| Collision meshes | `.dae` files accepted by ODE | DARTsim rejects degenerate `.dae` submeshes |
| Gazebo material colours | Collada embedded materials rendered | Ogre2 ignores embedded Collada materials |

---

## File-by-File Changes

### 1. `hunter_description/package.xml`

**Removed:**
```xml
<depend>rclcpp</depend>
<depend>rclcpp_lifecycle</depend>
```
This package contains no compiled C++ code; these were unused.

**Added:**
```xml
<exec_depend>gz_ros2_control</exec_depend>
```
Required for the `gz_ros2_control/GazeboSimSystem` hardware plugin loaded at runtime.

---

### 2. `hunter_description/CMakeLists.txt`

Stripped to minimal — removed `LANGUAGES CXX`, all `find_package` calls except `ament_cmake`:

```cmake
cmake_minimum_required(VERSION 3.16)
project(hunter_description)
find_package(ament_cmake REQUIRED)
install(
  DIRECTORY description launch config rviz meshes
  DESTINATION share/${PROJECT_NAME}/
)
ament_package()
```

**Why:** The package only installs files; no C++ compilation is needed.

---

### 3. `hunter_description/description/ros2_control.xacro`

**Complete rewrite.** The Humble version had conditional Classic/Sim branches controlled by a
`sim_gazebo` xacro argument. The Jazzy version is Harmonic-only.

Key changes:

**Hardware plugin:**
```xml
<!-- Before (Humble) -->
<plugin>gazebo_ros2_control/GazeboSystem</plugin>

<!-- After (Jazzy) -->
<plugin>gz_ros2_control/GazeboSimSystem</plugin>
```

**Gazebo system plugin:**
```xml
<!-- Before (Humble) -->
<plugin filename="libgazebo_ros2_control.so" name="gazebo_ros2_control">
  <parameters>$(find-pkg-share hunter_description)/config/...</parameters>
</plugin>

<!-- After (Jazzy) -->
<plugin filename="libgz_ros2_control-system.so" name="gz_ros2_control::GazeboSimROS2ControlPlugin">
  <parameters>$(find hunter_description)/config/...</parameters>
</plugin>
```

> **Pitfall:** `$(find-pkg-share pkg)` is a ROS 2 Python/XML launch substitution.
> Inside `.xacro` files you must use `$(find pkg)` (ROS 1 / xacro style).
> Using `find-pkg-share` in xacro causes an immediate launch crash:
> `Unknown substitution command [find-pkg-share]`.

**Mimic joint handling** (moved from physics level to ros2_control level):
```xml
<!-- rear_right_wheel and front_right_steering joints: no command interfaces, mimic params only -->
<joint name="rear_right_wheel_joint">
  <param name="mimic">rear_left_wheel_joint</param>
  <param name="multiplier">1</param>
  <state_interface name="velocity"/>
  <state_interface name="position"/>
</joint>
```

> **Important:** `<param name="mimic">` in ros2_control.xacro alone is NOT sufficient.
> `hardware_info.mimic_joints` (which gz_ros2_control reads) is populated exclusively from
> the URDF-level `<mimic>` tag. Both must be present. See robot_core.xacro section below.

---

### 4. `hunter_description/description/meshes.xacro`

**Mesh macro made visual-only:**
```xml
<!-- Before: mesh used for both visual and collision -->
<!-- After: .dae only for visual; collision is handled by primitives in robot_core.xacro -->
<xacro:macro name="mesh" params="name">
  <visual>
    <geometry>
      <mesh filename="file://$(find hunter_description)/meshes/${name}.dae" />
    </geometry>
  </visual>
</xacro:macro>
```

> **Pitfall:** DARTsim rejects `.dae` collision meshes that contain submeshes with zero-area
> normals (a common Collada artefact) with:
> `[Err] [Physics.cc] ... submesh will be ignored`
> The robot gets no collision geometry, falls through the floor, and the sim clock stalls.
> This also breaks all RViz TF transforms. Fix: simple primitives only for collision.

**Added `gz_material` macro** (Ogre2 doesn't render embedded Collada materials):
```xml
<xacro:macro name="gz_material" params="reference ambient diffuse specular">
  <gazebo reference="${reference}">
    <visual>
      <material>
        <ambient>${ambient}</ambient>
        <diffuse>${diffuse}</diffuse>
        <specular>${specular}</specular>
      </material>
    </visual>
  </gazebo>
</xacro:macro>
```

**Fixed `gazebo_friction` macro syntax** (Classic accepted attribute form; Harmonic requires text content):
```xml
<!-- Before (Classic / sdformat 11) -->
<mu1 value="1.0"/>

<!-- After (Harmonic / sdformat 14) -->
<mu>1.0</mu>
```

---

### 5. `hunter_description/description/robot_core.xacro`

**Added collision geometry** to all links (chassis + 4 wheels):
```xml
<!-- Chassis: box approximating body envelope -->
<collision>
  <origin xyz="0.046 0 -0.12" rpy="0 0 0"/>
  <geometry><box size="0.65 0.50 0.26"/></geometry>
</collision>

<!-- Wheels: cylinder (axis = local Z = axle direction after pi/2 joint rotation) -->
<collision>
  <origin xyz="0 0 0" rpy="0 0 0"/>
  <geometry><cylinder radius="0.165" length="0.12"/></geometry>
</collision>
```

**Fixed wheel joint effort limits and friction** for DARTsim:
```xml
<!-- Before (Humble) -->
<dynamics damping="0.2" friction="15"/>
<limit effort="10.0" velocity="10.0"/>

<!-- After (Jazzy) -->
<dynamics damping="0.2" friction="0.0"/>
<limit effort="200.0" velocity="10.0"/>
```

> **Pitfall:** DARTsim implements velocity control as a servo force capped at `effort`.
> If joint Coulomb `friction` > `effort`, the wheel can never start rotating.
> `friction=15 > effort=10` → both rear wheels permanently stalled.
> ODE (Classic) used `Joint::SetVelocity()` (hard kinematic constraint) that bypassed friction;
> DARTsim's force-capped servo does not.
> Fix: set `friction="0.0"` (surface contact model handles traction) and `effort` ≥ required torque.

**Kept URDF `<mimic>` tags** for both mimic joints:
```xml
<joint name="rear_right_wheel_joint" type="continuous">
  ...
  <mimic joint="rear_left_wheel_joint" multiplier="1" offset="0"/>
</joint>

<joint name="front_right_steering_joint" type="revolute">
  ...
  <mimic joint="front_left_steering_joint" multiplier="1" offset="0"/>
</joint>
```

> **Pitfall:** We initially removed these `<mimic>` tags to silence the DARTsim error
> (`Attempting to create mimic constraint ... not supported`). This silently emptied
> `hardware_info.mimic_joints`, so gz_ros2_control's software mimic P-controller never ran.
> Neither rear_right_wheel nor front_right_steering was being actively commanded.
> The robot appeared to move because the right rear wheel rolled passively (no joint friction),
> but the right front wheel never steered.
>
> **Correct behaviour:** Keep the URDF `<mimic>` tags. DARTsim logs the error and ignores the
> physics-level constraint, but gz_ros2_control reads `hardware_info.mimic_joints` (populated from
> the URDF tag) and implements its own velocity P-controller:
> `velocity_cmd = -(mimic_pos - parent_pos) * update_rate`
> This drives the mimic joints via `JointVelocityCmd` in the Gazebo ECS each simulation step.

**Increased steering velocity limit** for the mimic P-controller to track fast enough:
```xml
<!-- front_right_steering_joint -->
<limit ... velocity="10.0"/>   <!-- was 1.0 -->
```

**Added Gazebo material colour calls** (one per mesh link, at end of file):
```xml
<xacro:gz_material reference="chassis"
  ambient="0.35 0.35 0.35 1" diffuse="0.55 0.55 0.55 1" specular="0.3 0.3 0.3 1"/>
<xacro:gz_material reference="rear_left_wheel"
  ambient="0.05 0.05 0.05 1" diffuse="0.12 0.12 0.12 1" specular="0.05 0.05 0.05 1"/>
<!-- ... same for rear_right_wheel, front_left_wheel, front_right_wheel -->
```

---

### 6. `hunter_description/config/ackermann_like_controller.yaml`

**Changed `update_rate`:** `50` → `1000` Hz

> Gazebo Harmonic's default physics step is 1 ms (1000 Hz). Running the controller at 50 Hz
> causes a warning: `Desired controller update period (0.02s) is slower than the gazebo
> simulation period (0.001s)`. Setting 1000 Hz eliminates this and also gives the mimic
> P-controller a 1 ms update cycle for tight position tracking.

**Removed `use_stamped_vel: false`:**

> In Jazzy, `tricycle_controller` v4.39.0 dropped the `use_stamped_vel` parameter entirely.
> The controller always subscribes to `TwistStamped`. Keeping this parameter causes a startup
> warning. Teleop must be launched with `-p stamped:=true -p use_sim_time:=true`.

---

### 7. `hunter_gazebo/package.xml`

**Removed:**
```xml
<exec_depend>gazebo_ros</exec_depend>
<exec_depend>gazebo_ros2_control</exec_depend>
```

**Added:**
```xml
<exec_depend>ros_gz_interfaces</exec_depend>
```

Kept: `ros_gz_sim`, `ros_gz_bridge`, `gz_ros2_control`, `controller_manager`, `teleop_twist_keyboard`.

---

### 8. `hunter_gazebo/launch/launch_gz_sim.launch.py` and `launch_sim.launch.py`

Both files were rewritten for Gazebo Harmonic (they are now identical).

Key structural changes from Classic:

**`GZ_IP=127.0.0.1` environment variable (first action):**
```python
set_gz_ip = SetEnvironmentVariable('GZ_IP', '127.0.0.1')
```
> **Pitfall:** Without this, gz-transport binds to a non-loopback network interface on
> multi-interface Linux systems. The `create` node loops forever printing
> `Requesting list of world names` and the robot never spawns.

**Replaced gazebo_ros with ros_gz_sim:**
```python
# Before (Classic)
IncludeLaunchDescription('.../gazebo_ros/launch/gazebo.launch.py', ...)
Node(package='gazebo_ros', executable='spawn_entity.py', ...)

# After (Harmonic)
IncludeLaunchDescription('.../ros_gz_sim/launch/gz_sim.launch.py', ...)
Node(package='ros_gz_sim', executable='create', ...)
```

**Clock bridge added:**
```python
bridge = Node(
    package='ros_gz_bridge', executable='parameter_bridge',
    arguments=['/clock@rosgraph_msgs/msg/Clock[gz.msgs.Clock'],
)
```
> Gazebo Harmonic does not publish to `/clock` automatically. Without this bridge,
> nodes using `use_sim_time=true` never advance their clocks.

**Controller spawner chain** (spawn → joint_state_broadcaster → ackermann_controller):
```python
RegisterEventHandler(OnProcessExit(target_action=spawn_entity,
                                   on_exit=[load_joint_state_broadcaster]))
RegisterEventHandler(OnProcessExit(target_action=load_joint_state_broadcaster,
                                   on_exit=[load_ackermann_controller]))
```

---

### 9. `hunter_gazebo/config/gazebo_params.yaml`

Deprecated — this file contained Classic-specific `gazebo_ros` publish_rate settings that have
no equivalent in Gazebo Harmonic. The file is kept for reference but is not loaded by any launch file.

---

## Debugging Timeline

Below is the chronological sequence of bugs hit and their fixes, in the order they were discovered.

### Bug 1 — `Unknown substitution command [find-pkg-share]`
**Symptom:** Launch crashed immediately.
**Root cause:** `$(find-pkg-share hunter_description)` was used inside `ros2_control.xacro`.
**Fix:** Changed to `$(find hunter_description)` (xacro substitution syntax).

### Bug 2 — `Requesting list of world names` loop / robot never spawns
**Symptom:** `ros_gz_sim create` looped indefinitely; Gazebo GUI showed
`Waited for 10s for a subscriber to [/gazebo/starting_world]`.
**Root cause:** gz-transport was binding to a non-loopback interface.
**Fix:** Added `SetEnvironmentVariable('GZ_IP', '127.0.0.1')` as first launch action.

### Bug 3 — Robot falls through floor / sim clock stalls / no RViz TF
**Symptom:** Robot spawned but had no collision, fell through the ground. RViz showed no
TF frames. The `/clock` topic was frozen.
**Root cause:** DARTsim rejected all `.dae` collision meshes
(`[Err] ... submesh will be ignored`). The robot had zero collision geometry.
**Fix:** Made `mesh` macro visual-only; added `<box>` and `<cylinder>` collision primitives.

### Bug 4 — `[FATAL] Failed loading controller ackermann_like_controller`
**Symptom:** Controller spawner failed immediately.
**Root cause:** `ros-jazzy-tricycle-controller` was not installed.
**Fix:** `sudo apt install ros-jazzy-tricycle-controller`

### Bug 5 — Robot white / no colours in Gazebo Harmonic
**Symptom:** Robot appeared fully white instead of dark grey/black.
**Root cause:** Ogre2 (Harmonic renderer) ignores materials embedded in Collada `.dae` files.
**Fix:** Added explicit `<gazebo reference="..."><visual><material>` blocks via `gz_material` macro.

### Bug 6 — DARTsim mimic constraint error
**Symptom:** `[Err] Attempting to create mimic constraint for joint ... not supported`
**Root cause:** DARTsim does not implement physics-level URDF mimic constraints.
**Fix:** Non-fatal — keep URDF `<mimic>` tags for gz_ros2_control, accept the log error.

### Bug 7 — Controller period warning
**Symptom:** `Desired controller update period (0.02s) is slower than the gazebo simulation period (0.001s)`
**Fix:** Changed `update_rate: 50` → `update_rate: 1000` in YAML.

### Bug 8 — Teleop does nothing (type mismatch)
**Symptom:** `teleop_twist_keyboard` appeared to publish but robot ignored commands.
**Root cause:** Jazzy `tricycle_controller` v4.39.0 removed `use_stamped_vel` and always
subscribes to `TwistStamped`. `teleop_twist_keyboard` defaults to `Twist`.
**Fix:** Launch teleop with `-p stamped:=true`.

### Bug 9 — Teleop commands rejected by controller (time mismatch)
**Symptom:** Commands arrived at the right topic but `cmd_vel_timeout` fired immediately.
**Root cause:** Controller uses sim time; teleop without `use_sim_time:=true` stamps
messages with wall time. `header.stamp` was ~86000 s behind sim time → timeout fired instantly.
**Fix:** Launch teleop with `-p use_sim_time:=true`.

### Bug 10 — Robot receives commands but does not move (joint effort vs friction)
**Symptom:** Odometry stayed at `(0, 0)` despite correct `TwistStamped` commands reaching
the controller. Joint states showed near-zero velocities.
**Root cause:** `rear_left_wheel_joint` had `effort="10.0"` N·m and `friction="15"` N·m.
DARTsim servo force (capped at `effort`) could not overcome Coulomb joint friction.
ODE (Classic) bypassed friction via hard kinematic `SetVelocity()`.
**Fix:** Set `friction="0.0"`, `effort="200.0"` on both rear wheel joints.

### Bug 11 — Only one front wheel steers (mimic P-controller not running)
**Symptom:** `front_left_steering_joint` tracked correctly; `front_right_steering_joint` stayed at 0.
**Root cause:** To silence the DARTsim error (Bug 6 above), the URDF `<mimic>` tags had been
removed. `hardware_info.mimic_joints` (the struct gz_ros2_control reads) is populated
**exclusively from the URDF `<mimic>` tag**, not from `<param name="mimic">` in
ros2_control.xacro. With an empty `hardware_info.mimic_joints`, gz_ros2_control's mimic
P-controller never ran for any joint.
**Fix:** Added back URDF `<mimic>` tags to `rear_right_wheel_joint` and
`front_right_steering_joint`. DARTsim logs the error but continues; gz_ros2_control's
software mimic handles the joint tracking independently.

---

## Teleop Quick Reference

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard \
  --ros-args \
  -p stamped:=true \
  -p use_sim_time:=true \
  --remap cmd_vel:=/ackermann_like_controller/cmd_vel
```

---

## Expected Log Noise (non-fatal)

```
[Err] [Physics.cc:1808] Attempting to create mimic constraint for joint
      'rear_right_wheel_joint' ... physics engine does not support mimic constraints
```
This fires for both mimic joints. Ignore it — gz_ros2_control handles mimic via software.

```
QML: Binding loop detected for property "text" in
     QQuickTextInputPrivate::mirrorChange()
```
Qt cosmetic issue in the Gazebo GUI. Ignore.
