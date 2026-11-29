# ROS 2 Turtlesim — Day 1 Progress

**Author:** amanr
**Date:** Day 1
**Environment:** Ubuntu 24.04 (Noble) + ROS 2 Jazzy Jalisco
**Package used:** `turtlesim`
**Distro verified:** `jazzy` (via `echo $ROS_DISTRO`)

---

## What I did today (step by step)

### 1. Installed ROS 2
- Installed **ROS 2 Jazzy Jalisco** (the distro for Ubuntu 24.04 Noble) on Ubuntu.
- Added the setup source line to `~/.bashrc` so ROS loads automatically in every new terminal:

```bash
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
```

- In any terminal that was already open, source it manually:

```bash
source /opt/ros/jazzy/setup.bash
```

### 2. Ran Turtlesim for the first time
Started the simulator node in one terminal:

```bash
ros2 run turtlesim turtlesim_node
```

A blue window opened with a turtle in the centre. This is the **turtlesim** simulator — a simple demo world used to learn ROS 2 basics.

### 3. Drove the turtle with the keyboard (teleop)
In a **second terminal**, ran the keyboard teleop node:

```bash
ros2 run turtlesim turtle_teleop_key
```

Output:

```
Reading from keyboard
---------------------------
Use arrow keys to move the turtle.
Use g|b|v|c|d|e|r|t keys to rotate to absolute orientations. 'f' to cancel a rotation.
'q' to quit.
```

- Use the **arrow keys** to move the turtle around.
- Use **g|b|v|c|d|e|r|t** to rotate the turtle to absolute orientations.
- Press **'q'** to quit teleop.

### 4. Explored rqt with plugins
`rqt` is a Qt-based framework for GUI development in ROS 2. I started it with:

```bash
rqt
```

Then from the **Plugins** menu I added tools, including:
- **Plugins → Introspection → Node Graph** — visualises running nodes and topics as a graph.
- **Plugins → Visualization → Topic Monitor** — shows live topic data and publication rates.

This helped me *see* the nodes, topics and messages that turtlesim was using.

### 5. Verified the ROS 2 distro
Confirmed the installed distro from the terminal (this is the quickest check):

```bash
amanr@KRAFT:~$ ros2 --version
usage: ros2 [-h] [--use-python-default-buffering]
            Call `ros2 <command> -h` for more detailed usage. ...
ros2: error: unrecognized arguments: --version
amanr@KRAFT:~$ echo $ROS_DISTRO
jazzy
```

- `ros2 --version` is **not** a valid flag — the `ros2` CLI doesn't support it (it actually errors out).
- The reliable way to see the distro is `echo $ROS_DISTRO`, which prints **`jazzy`**.

> **Tip:** `$ROS_DISTRO` is an environment variable set when you source the ROS setup file (`/opt/ros/jazzy/setup.bash`). If it prints nothing, ROS isn't sourced in the current terminal yet.

### 6. Used the Service Caller
`rqt`'s **Service Caller** plugin lets you call services interactively.

- **Plugins → Services → Service Caller**
- Selected the service **`/spawn`** to spawn a new turtle (e.g. `turtle2`) in the world.
- Also called **`/set_pen`** and **`/clear`** to test service calls.

### 7. Changed the pen (path) colour
The turtle draws a line as it moves. I changed the pen colour using the `/set_pen` service:

```bash
ros2 service call /turtle1/set_pen turtlesim/srv/SetPen "{r: 255, g: 0, b: 0, width: 3, off: 0}"
```

This made the turtle's trail red. You can set any RGB values (`r`, `g`, `b`), the line `width`, and put the pen `off` (1 = no drawing).

### 8. Switched control from one turtle to another
After spawning a second turtle (`turtle2`), I re-mapped the teleop node to control **turtle2** instead of the default `turtle1`:

```bash
ros2 run turtlesim turtle_teleop_key --ros-args --remap turtle1/cmd_vel:=turtle2/cmd_vel
```

Output:

```
[WARN] [1795947392.272795696] [rcl]: Found remap rule 'turtle1/cmd_vel:=turtle2/cmd_vel'. This syntax is deprecated. Use '--ros-args --remap turtle1/cmd_vel:=turtle2/cmd_vel' instead.
Reading from keyboard
---------------------------
Use arrow keys to move the turtle.
Use g|b|v|c|d|e|r|t keys to rotate to absolute orientations. 'f' to cancel a rotation.
'q' to quit.
```

Now the arrow keys drive **turtle2** instead of turtle1.

> **Note on the warning:** the command ran successfully, but the `--ros args` syntax I used is **deprecated**. The correct modern syntax is `--ros-args --remap ...` (with hyphens, no space after `--ros`). I'll use the correct form from now on.

---

## Commands summary
| Task | Command |
|------|---------|
| Start simulator | `ros2 run turtlesim turtlesim_node` |
| Keyboard teleop | `ros2 run turtlesim turtle_teleop_key` |
| GUI tools | `rqt` |
| Spawn another turtle | `ros2 service call /spawn turtlesim/srv/Spawn "{x: 2, y: 2, theta: 0.2}"` |
| Change pen colour | `ros2 service call /turtle1/set_pen turtlesim/srv/SetPen "{r: 255, g: 0, b: 0, width: 3, off: 0}"` |
| Control turtle2 | `ros2 run turtlesim turtle_teleop_key --ros-args --remap turtle1/cmd_vel:=turtle2/cmd_vel` |

---

## Concepts learned
- **Nodes** — `turtlesim_node` and `turtle_teleop_key` are two separate nodes.
- **Topics** — the teleop node publishes velocity to the topic `turtle1/cmd_vel`; the simulator subscribes to it.
- **Services** — request/reply calls like `/spawn` and `/set_pen`.
- **Remapping** — overriding a topic name at runtime with `--remap old:=new`.
- **rqt plugins** — Node Graph, Topic Monitor, Service Caller.

## Next steps
- Try `ros2 node list` and `ros2 topic list` to inspect nodes and topics from the CLI.
- Try `ros2 topic echo /turtle1/cmd_vel` to see the velocity messages being sent.
- Try drawing shapes by combining teleop with pen colour changes.
