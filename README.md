# TurtleBot3 Waffle – Custom Maze Navigation

This repository provides launch files, world files, and map configurations to simulate the **TurtleBot3 Waffle model** navigating through a **custom maze environment** using ROS2 and the Navigation2 (Nav2) stack.

---

## 🚀 Features
- Launch files for initializing TurtleBot3 Waffle in **Gazebo** and **RViz2**
- Custom **maze world** for navigation and obstacle avoidance testing
- Map files (`.pgm` + `.yaml`) for localization and path planning
- Integration with **Nav2** for autonomous navigation
- Modular structure for extending to new environments or robot models

---

## 🛠 Dependencies
Make sure the following are installed in your ROS2 workspace:

- **ROS2** (tested with Humble/Foxy)
- **Navigation2 (Nav2)**
- **RViz2**
- **Gazebo**
- **TurtleBot3 packages** (clone from GitHub into your workspace)

---

## 📂 Setup Instructions

1. **Clone TurtleBot3 packages in your workspace**:
   git clone https://github.com/ROBOTIS-GIT/turtlebot3_simulations.git
   
2.**Add launch file and world file of this repo in your workspace-turtlebot3_gazebo-launch & worlds**
3. **Copy map files from repo**
4. **launch your simulation** 


5. **You can use python file(nav2_test.py) for autmation of turtle navigation using python (depends on you you can still navigate robot in Rviz2 by giving pose**
