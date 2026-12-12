# LiDAR-Based Deep Reinforcement Learning for Mobile Robot Navigation in Palm Oil Plantation

Bachelor's Final Year Project (FYP), Bachelor of Engineering (Honours) Mechanical,
School of Mechanical Engineering, Universiti Teknologi MARA (UiTM), February 2025.

- **Author:** Muhammad Mujahid Bin Ahmad Fua'ad
- **Supervisor:** Assoc. Prof. Dr. Wan Nurshazwani Wan Zakaria

> This project builds on the open-source **DRL-robot-navigation** repository by
> **Reinis Cimurs** (MIT License). See [CREDITS.md](CREDITS.md) for full attribution.

## Abstract

Mobile robot navigation in agriculture, particularly in palm oil plantations, presents
unique challenges due to the complex and dynamic nature of the environment. Because
image processing is computationally expensive, this project focused on improving mobile
robot navigation in palm oil plantations using LiDAR-based Deep Reinforcement Learning
(DRL) for path planning. Experimental tests measured speed, manoeuvrability, robot safety
and time to complete tasks in scenarios with no obstacles, static obstacles and dynamic
obstacles, in ROS Gazebo and in a lab environment. Results show the algorithm reaches its
goals and produces continuous goal-to-goal motion, indicating that it perceives its
environment and outputs continuous actions in simulation.

## Method in brief

- **Algorithm:** TD3 (Twin Delayed Deep Deterministic Policy Gradient), PyTorch.
- **Robot:** TurtleBot3 Waffle Pi (simulated in Gazebo, and tested in a lab).
- **Sensing:** simulated Velodyne 3D LiDAR / 2D laser readings, goal given in polar coordinates.
- **Stack:** ROS Noetic, Ubuntu 20.04, Python 3.8, Gazebo 11, TensorBoard.

## Repository layout

```
.
├── code/2dDRLnav/            Full programming code (adapted from DRL-robot-navigation, Noetic-Turtlebot branch)
│   ├── TD3/                  Training / testing scripts and environment wrappers
│   │   ├── train_velodyne_td3.py   TD3 training loop (tuned hyper-parameters, 0.26 m/s TB3 speed limit)
│   │   ├── test_velodyne_td3.py    Run a trained policy, save trajectories
│   │   ├── velodyne_env.py         Gazebo environment for the plantation-like world (obstacle layout, reward)
│   │   ├── velodyne_tb3.py         Variant environment for the lab / testing world
│   │   ├── replay_buffer.py        Experience replay
│   │   ├── assets/                 multi_robot_scenario.launch (robot model + spawn pose)
│   │   ├── pytorch_models/         Trained actor / critic weights are saved here (not committed)
│   │   ├── results/                Evaluation rewards (.npy) are saved here (not committed)
│   │   └── runs/                   TensorBoard logs are written here (not committed)
│   ├── catkin_ws/src/        ROS packages: multi_robot_scenario, turtlebot3, velodyne_simulator
│   │   └── turtlebot3/turtlebot3_bringup/launch/  labsetting*.world, testing.world (my custom worlds)
│   ├── README_UPSTREAM.md    Original README of the upstream repository
│   └── LICENSE_UPSTREAM_MIT  Original MIT licence of the upstream repository
├── docs/
│   ├── thesis/               Final thesis (D4)
│   └── poster/               FYP poster
├── CREDITS.md
└── LICENSE
```

## Changes made relative to the upstream code

- Switched robot model to **TurtleBot3 Waffle Pi** and changed spawn pose (`TD3/assets/multi_robot_scenario.launch`).
- Scaled linear velocity to the TurtleBot3 limit (0.26 m/s); training on CPU.
- Tuned TD3 hyper-parameters: learning rate 1e-4, batch size 50, discount 0.99, policy noise 0.1,
  max 200 steps per episode, evaluation every 1e4 steps; collision reward threshold adjusted.
- New obstacle layouts / goal-rejection zones, goal and collision distances, and `TIME_DELTA = 1` in
  `velodyne_env.py`; trajectory saving and plotting (matplotlib).
- Added `velodyne_tb3.py` (lab-world variant) and custom Gazebo worlds
  (`labsetting.world`, `labsetting2.world`, `testing.world`).
- Modified TurtleBot3 Waffle Pi URDF / Gazebo xacro and bringup launch files for the setup used.

## Quick start

Requirements: Ubuntu 20.04, ROS Noetic, Gazebo 11, Python 3.8, PyTorch, TensorBoard, `squaternion`.

```bash
cd code/2dDRLnav/catkin_ws && catkin_make
export ROS_HOSTNAME=localhost ROS_MASTER_URI=http://localhost:11311 ROS_PORT_SIM=11311
export GAZEBO_RESOURCE_PATH=$(pwd)/src/multi_robot_scenario/launch
source devel/setup.bash
cd ../TD3
python3 train_velodyne_td3.py     # train
tensorboard --logdir runs         # monitor
python3 test_velodyne_td3.py      # test a trained model
```

## Continuation

This work continues as a master's study on DRL navigation for a **tracked** mobile robot in
plantation terrain (separate repository).

## License

The upstream code is MIT-licensed (© 2021 Reinis Cimurs) and that licence is kept.
Bundled ROS packages keep their own licences (see [CREDITS.md](CREDITS.md)).
My modifications are released under the MIT License (see [LICENSE](LICENSE)).
The thesis and poster in `docs/` are © Muhammad Mujahid Bin Ahmad Fua'ad, all rights reserved.
