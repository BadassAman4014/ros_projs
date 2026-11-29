# 🦾 ros_projs — ROS 2 Learning Repository

This is my **personal learning repository** for robotics development with **ROS 2**.
It documents my progress day by day as I explore the ROS 2 toolchain — from running
my first node to controlling turtles, calling services, and building real packages.

> ⚠️ **Purpose:** This is a *learning* repo. Code here is for experimentation and
> note-taking, not production. Expect TODOs, toy examples, and frequent refactors.

---

## 📈 Progress Chart

| Status | Date | Focus | What I learned | Link |
|:------:|:-----|:------|:---------------|:-----|
| ✅ | Day 1 | **turtlesim & tools** | ROS 2 install, running turtlesim, teleop, rqt plugins, service calling, changing pen colour, remapping control to turtle2 | [Day 1 →](Day_1/turtlesim/README.md) |
| ⏳ | Day 2 | TBD | Coming soon | — |
| ⏳ | Day 3 | TBD | Coming soon | — |
| ⏳ | Future | TBD | Planned | — |

**Legend:** ✅ Done · ⏳ In progress / planned

---

## 📁 Repo Structure

```
ros_projs/
├── README.md                 ← you are here
├── .gitignore
└── Day_1/
    └── turtlesim/
        └── README.md         ← Day 1 detailed write-up
```

---

## 🚀 Quick Start (Day 1 recap)

```bash
# 1. Source your distro (Jazzy on Ubuntu 24.04)
source /opt/ros/jazzy/setup.bash

# 2. Run the turtlesim simulator (terminal 1)
ros2 run turtlesim turtlesim_node

# 3. Control it with the keyboard (terminal 2)
ros2 run turtlesim turtle_teleop_key
```

---

## 🧭 Next Steps

- [ ] Day 2: inspect topics & nodes with `ros2 topic echo`, `ros2 node list`
- [ ] Start a real package with `ros2 pkg create`
- [ ] Add a small publisher/subscriber (Python + C++)
- [ ] Record & play back with `ros2 bag`

---

*Made with 💻 by [BadassAman4014](https://github.com/BadassAman4014)*
