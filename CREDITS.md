# Credits and Attribution

## Main source code: DRL-robot-navigation (Reinis Cimurs)

The DRL navigation code in `code/2dDRLnav/` is adapted from:

- **Repository:** https://github.com/reiniscimurs/DRL-robot-navigation (branch `Noetic-Turtlebot`)
- **Author:** Reinis Cimurs (GitHub: [reiniscimurs](https://github.com/reiniscimurs))
- **License:** MIT, Copyright (c) 2021 reiniscimurs. Full text kept in
  [`code/2dDRLnav/LICENSE_UPSTREAM_MIT`](code/2dDRLnav/LICENSE_UPSTREAM_MIT).
- **Tutorial:** https://medium.com/@reinis_86651/deep-reinforcement-learning-in-mobile-robot-navigation-tutorial-part1-installation-d62715722303
- The images `training.gif`, `env1.png`, `velodyne.png`, `burger.png` and `waffle.png` come from that repository.

Please cite the original paper when using this code:

```bibtex
@ARTICLE{9645287,
  author={Cimurs, Reinis and Suh, Il Hong and Lee, Jin Han},
  journal={IEEE Robotics and Automation Letters},
  title={Goal-Driven Autonomous Exploration Through Deep Reinforcement Learning},
  year={2022}, volume={7}, number={2}, pages={730-737},
  doi={10.1109/LRA.2021.3133591}}
```

## Bundled ROS packages (inside `code/2dDRLnav/catkin_ws/src/`)

| Package | Source | License |
|---|---|---|
| `turtlebot3` | ROBOTIS, https://github.com/ROBOTIS-GIT/turtlebot3 | Apache 2.0 (`turtlebot3/LICENSE`) |
| `velodyne_simulator` | https://github.com/lmark1/velodyne_simulator (fork of Dataspeed Inc.'s velodyne_simulator) | BSD (`velodyne_simulator/LICENSE`) |
| `multi_robot_scenario` | Included in DRL-robot-navigation (Pioneer 3-DX models and sensors) | see upstream repository |

## Algorithm

TD3: S. Fujimoto, H. van Hoof, D. Meger, "Addressing Function Approximation Error in
Actor-Critic Methods," ICML 2018.

## Academic

- Supervisor: Assoc. Prof. Dr. Wan Nurshazwani Wan Zakaria, School of Mechanical Engineering, UiTM.

## My work

Modifications, custom worlds, thesis and poster by
Muhammad Mujahid Bin Ahmad Fua'ad (GitHub: roycamtono). See the README for the list of changes.
