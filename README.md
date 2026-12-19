# FollowMe: Autonomous Shopping Cart

**[Complete project page](https://zr057.github.io/projects/follow-me-shopping-robot.html)** · **[中文](README_CN.md)** · **[Reproducibility](docs/REPRODUCIBILITY.md)**

An indoor mobile-robot project investigating how UWB target sensing, global-local path planning, and motion control can support stable target following under measurement noise, moving goals, and obstacles. The planning algorithms were developed and evaluated in MATLAB, then integrated and validated on a ROS mobile-robot platform.

| Research question | My role | Main methods | Validation |
| --- | --- | --- | --- |
| How can a mobile platform maintain stable indoor following while the target and local obstacle configuration change? | Project lead; path-planning development, system integration, and experimental analysis | UWB range/bearing, variable-step Kalman filtering, improved A*, improved DWA, ROS, and STM32 control | Nine UWB trajectories and ten repeated navigation trials |

<p align="center">
  <img src="assets/prototype/final-mobile-platform.jpg" width="620" alt="ROS mobile robot used to validate autonomous following and obstacle avoidance">
</p>

## Evidence at a glance

| Evaluation item | Result |
| --- | ---: |
| Mean following distance | **1.39 m** |
| Intended following interval | **1.0–1.5 m** |
| Mean lateral offset | **0.012 ± 0.012 m** |
| Travel-distance error | **0.15 ± 0.07%** |
| Mean heading deviation | **1.9 ± 1.0°** |
| Trajectory roughness | **0.0384 → 0.0100 m** |

## Research approach

1. **Target sensing:** two vehicle-mounted UWB receivers and one target-worn tag provide relative bearing and range without presenting the arrangement as three-anchor TOA trilateration.
2. **State estimation:** a variable-step Kalman filter uses measurement timestamps to reduce the effect of irregular sampling and measurement fluctuation.
3. **Global planning:** the improved A* uses target-oriented direction screening, obstacle-aware heuristic weighting, and redundant-node removal.
4. **Local planning:** the improved DWA evaluates heading, obstacle clearance, and speed while remaining guided by the global route.
5. **Motion execution:** ROS coordinates sensing, mapping, navigation, and planning, while the STM32 controller executes the resulting motion commands.
6. **Validation:** MATLAB simulations evaluate planning efficiency across static and dynamic scenarios; ROS-platform trials evaluate navigation, target following, and obstacle avoidance.

## Planning results

Across the reported **15×15, 30×30, and 45×45** simulated maps, the improved A* achieved the following average changes relative to the baseline:

| Metric | Average change |
| --- | ---: |
| Path length | **−1.26%** |
| Explored nodes | **−51.98%** |
| Turning points | **−38.72%** |
| Cumulative turning angle | **−53.09%** |

The larger numerical example belongs specifically to the **45×45 map**, rather than representing the three-map average: explored nodes decreased from **785 to 202** (**−74.27%**), runtime from **0.1321 s to 0.0473 s**, and cumulative turning angle from **540° to 218.68°**.

The fused A*/DWA workflow was evaluated in five MATLAB scenarios covering lane changes, turns, a U-turn, and moving-obstacle avoidance. The improved evaluation function kept local trajectories consistent with the globally planned route while accounting for heading, obstacle clearance, and speed.

| Original MATLAB result | Original ROS experiment output |
| --- | --- |
| <img src="assets/experiments/astar-comparison-30x30-en.png" width="420" alt="Baseline and improved A-star paths on a 30 by 30 grid map"> | <img src="assets/experiments/ros-improved-planner.png" width="420" alt="Improved planner during a ROS obstacle-avoidance experiment"> |
| Baseline A* (red) and improved A* (green) on the 30×30 map. | Global-route guidance and local obstacle avoidance in the physical-platform experiment. |

## Physical platform and validation

| Module | Configuration | Function |
| --- | --- | --- |
| Onboard computer | Jetson Orin NX | ROS and algorithm execution |
| Chassis controller | STM32 drive board | Motor control |
| LiDAR | Leishen C16 | Local obstacle sensing |
| UWB | DWM3220 dual-receiver arrangement | Target distance and direction |
| IMU | ICM20948 | Attitude and motion measurement |
| Platform | ROS mobile robot | Trajectory execution and physical validation |
| Encoder | 500-line AB encoder | Wheel-speed feedback |

| Indoor experiment layout | Static obstacle-avoidance test |
| --- | --- |
| <img src="assets/experiments/final-experiment-scene.jpg" width="420" alt="Mobile platform in the indoor experiment layout"> | <img src="assets/experiments/static-obstacle-avoidance.jpg" width="420" alt="Static obstacle-avoidance test"> |

- **UWB filtering:** three walking routes repeated three times; MSE 0.0143 m², MAE 0.0938 m, maximum deviation 0.2847 m, and 73.04% trajectory-roughness reduction.
- **Repeated navigation:** ten trials between fixed start and target positions, with a mean lateral offset of 0.012 ± 0.012 m and a mean heading deviation of 1.9 ± 1.0°.
- **Target following:** mean distance 1.39 m, maintained within the intended 1.0–1.5 m interval after turning transients.
- **Obstacle avoidance:** physical tests demonstrated detouring while the target-following workflow remained active.

Relative to the traditional fused planner, ROS-platform experiments reduced path length and runtime by **1.34%** and **17.88%** in static-obstacle tests, and by **5.70%** and **20.84%** in dynamic-obstacle tests.

## My contribution

**Project lead · Path-planning development · System integration · Experimental analysis**

- Coordinated the five-member team's technical route and module interfaces.
- Developed and refined the A* global-planning workflow.
- Participated in A*/DWA integration and ROS/chassis debugging.
- Organized simulation and physical experiments.
- Evaluated positioning, trajectory, planning, and following performance.
- Managed project documentation and final presentation materials.

## Reproducible implementation

The project combined MATLAB algorithm development with ROS/C++ sensing and navigation integration and STM32 motion control. This repository organizes executable reference implementations of the planning methods and regression tests for inspection and reuse.

- [`astar.py`](src/follow_me_planner/astar.py): baseline and improved grid planning
- [`dwa.py`](src/follow_me_planner/dwa.py): DWA-style local trajectory evaluation
- [`tests/`](tests): reachability, collision-safety, and regression tests

```bash
python -m unittest discover -s tests -v
```

## Evaluation scope

- MATLAB experiments cover static-grid planning and five dynamic driving scenarios.
- ROS-platform experiments cover Gmapping-based environment mapping, autonomous navigation, and static/dynamic obstacle avoidance.
- UWB experiments cover target-state filtering, repeated navigation, and following-distance control in indoor environments.

**Project:** Undergraduate Innovation Training Project, Hefei University of Technology · **Period:** Apr 2025–Apr 2026
