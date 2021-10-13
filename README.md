# Maze-Solving-Bot

**2021** · ROS 1 · Gazebo · Sahayak robot · LiDAR

Simulation of a robot using the Robot Operating System (ROS) for solving a simply
connected maze built in Gazebo, using the wall-following algorithm.

![The robot solving the maze](media/maze_solved.gif)

## Overview

As children we've all solved mazes; the interesting question is how a robot does it with
no prior knowledge of the environment. This project simulates exactly that: a robot
equipped with a LiDAR sensor explores a maze in Gazebo and solves it on its own. The robot
is not told the layout, and the maze is never mapped in advance.

## Approach

The work was done in three stages.

**1. Motion control of the Sahayak bot.** The bot is driven by publishing velocities to
its joint velocity controllers, which set the speed of each wheel. All higher-level
behaviour is built on top of that primitive.

**2. Wall following on a single wall.** The LiDAR streams distance readings over a
180° span. Applying conditions to those readings — and to the joint velocity commands —
lets the bot follow a wall from either side and steer away before a collision when it
reaches a turn. Several velocities were tested to find values that avoid clipping walls
while turning.

**3. Solving the maze.** The maze is *simply connected*: it has no detached walls and no
loops, so following one wall is guaranteed to reach the exit. The bot follows the left
wall until it leaves the maze. This is reliable but not optimal — a wall follower takes a
longer path than a planned one would.

| A simply connected maze | LiDAR sensor | Sahayak bot with LiDAR |
| --- | --- | --- |
| ![Simply connected maze](media/simply_connected_maze.png) | ![LiDAR sensor](media/lidar_sensor.jpg) | ![Sahayak bot with LiDAR](media/sahayak_with_lidar.png) |

## Results

### Motion control of the Sahayak bot

![Motion control](media/motion_control.gif)

### Wall following on a single wall

![Wall following](media/wall_following_single_wall.gif)

### Solving the maze environment

![Solving the maze](media/maze_solved.gif)

## Tools and libraries

- **Python** — the control nodes
- **ROS** — communication between the LiDAR, controllers and nodes
- **Gazebo** — the simulated environment and the maze
- **LiDAR** — the distance sensor the robot navigates with

## Repository layout

| Path | Contents |
| --- | --- |
| `CODES/` | `Maze Solver.py` and `Wall Follower.py` — the control nodes |
| `Maze-solver/sahayak/` | Sahayak robot description: URDF, meshes, launch files, maze worlds |
| `Maze-solver/sahayak_control/` | Joint velocity controller configuration |
| `Maze-solver/realsense_gazebo_plugin/` | Gazebo plugin used for the simulated depth sensor |

## Requirements

1. ROS, Gazebo, Sahayak (Robot)
2. Clone the repository
3. Run the following commands in the terminal:

```shell
pip install -r requirement.txt
```

- Required ROS Packages

```shell
xargs sudo apt install < ros_requirements.txt
```

- Launch command
  `teleop.launch` to launch all ROS Controllers along with Gazebo.

4. Run the required Python code in the terminal, specifying the correct path.

## Output

Full simulation run:

https://user-images.githubusercontent.com/92040573/137119269-44569c32-5164-4df7-8844-a2d03bc3b79f.mp4

## Team

**Members:** Smit Gala, Malhar Limaye, Madhav Ishwar, Laeba Sayed, Jyoti Thakur

**Mentors:** Sania Subhedar, Karthik Raman, Prathamesh Ringe, Yagnesh Devada, Sushlok Shah

## Credit

The project write-up and the figures in this README come from the **IvLabs** (Robotics &
AI Lab, VNIT Nagpur) project page: <https://ivlabs.in/maze-solver-2/> (2021).
