# FollowMe: Autonomous Shopping Cart

**[Complete project page](https://zr057.github.io/projects/follow-me-shopping-robot.html)** · **[中文](README_CN.md)** · **[Reproducibility](docs/REPRODUCIBILITY.md)**

An indoor mobile-robot project investigating how UWB target sensing, global-local path planning, and motion control can support stable target following under measurement noise, moving goals, and obstacles. The complete workflow was first developed and validated on a Jetson-based Ackermann research platform; the validated system was then applied to a differential-drive shopping-cart prototype.

| Research question | My role | Main methods | Validation |
| --- | --- | --- | --- |
| How can a mobile platform maintain stable indoor following while the target and local obstacle configuration change? | Project lead; path-planning development, system integration, and experimental analysis | UWB range/bearing, variable-step Kalman filtering, improved A*, adaptive DWA, ROS, and STM32 control | Nine UWB trajectories and ten repeated navigation trials |

<p align="center">
  <img src="assets/prototype/final-mobile-platform.jpg" width="620" alt="Ackermann mobile robot used to develop and validate the autonomous following system">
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
4. **Local planning:** the adaptive DWA balances goal direction, obstacle clearance, speed, and consistency with the global route.
5. **Motion execution:** ROS coordinates sensing and planning, while the STM32 chassis controller converts planned motion into Ackermann steering and drive commands.
6. **Validation:** simulation studies evaluate planning efficiency, and physical trials evaluate positioning, navigation, target following, and obstacle avoidance.

## Planning results

Across the reported **15×15, 30×30, and 45×45** simulated maps, the improved A* achieved the following average changes relative to the baseline:

| Metric | Average change |
| --- | ---: |
| Path length | **−1.26%** |
| Explored nodes | **−51.98%** |
| Turning points | **−38.72%** |
| Cumulative turning angle | **−53.09%** |

The larger numerical example belongs specifically to the **45×45 map**, rather than representing the three-map average: explored nodes decreased from **785 to 202** (**−74.27%**), runtime from **0.1321 s to 0.0473 s**, and cumulative turning angle from **540° to 218.68°**.

The local planner adds a target-distance term and adjusts obstacle-avoidance weights according to local clearance. The fused A*/DWA workflow was evaluated in straight, turning, U-turn, and obstacle-avoidance scenarios.

## Physical platform and validation

| Module | Configuration | Function |
| --- | --- | --- |
| Onboard computer | Jetson Orin NX Super 16GB | ROS and algorithm execution |
| Chassis controller | STM32F407VET6 | Motor and steering control |
| LiDAR | Leishen C16 | Local obstacle sensing |
| UWB | DWM3220 dual-receiver arrangement | Target distance and direction |
| IMU | ICM20948 | Attitude and motion measurement |
| Chassis | Ackermann-steering platform | Trajectory execution |
| Encoder | 500-line AB encoder | Wheel-speed feedback |

| Indoor experiment layout | Static obstacle-avoidance test |
| --- | --- |
| <img src="assets/experiments/final-experiment-scene.jpg" width="420" alt="Mobile platform in the indoor experiment layout"> | <img src="assets/experiments/static-obstacle-avoidance.jpg" width="420" alt="Static obstacle-avoidance test"> |

- **UWB filtering:** three walking routes repeated three times; MSE 0.0143 m², MAE 0.0938 m, maximum deviation 0.2847 m, and 73.04% trajectory-roughness reduction.
- **Repeated navigation:** ten trials between fixed start and target positions, with a mean lateral offset of 0.012 ± 0.012 m and a mean heading deviation of 1.9 ± 1.0°.
- **Target following:** mean distance 1.39 m, maintained within the intended 1.0–1.5 m interval after turning transients.
- **Obstacle avoidance:** physical tests demonstrated detouring while the target-following workflow remained active.

## Application on the differential-drive shopping-cart prototype

After the sensing, planning, following, and control workflow had been validated on the Ackermann research platform, the team applied it to a differential-drive shopping-cart prototype. This application stage adapted motion commands to differential steering and integrated the motorized drive, LiDAR, onboard computing, power supply, and controllers within the cart structure. The quantitative results above were obtained on the Ackermann research platform; the shopping-cart prototype is the differential-drive application platform.

<p align="center">
  <img src="assets/prototype/final-prototype.png" width="760" alt="Differential-drive shopping-cart application prototype">
</p>

## My contribution

**Project lead · Path-planning development · System integration · Experimental analysis**

- Coordinated the five-member team's technical route and module interfaces.
- Developed and refined the A* global-planning workflow.
- Participated in A*/DWA integration and ROS/chassis debugging.
- Organized simulation and physical experiments.
- Evaluated positioning, trajectory, planning, and following performance.
- Managed project documentation and final presentation materials.

## Public code scope

The original integrated system used ROS, C++ sensor interfaces, STM32 control, and MATLAB planning experiments. This repository provides a compact Python reconstruction of the planning logic so that the algorithms can be inspected and tested; it is not presented as the original ROS workspace.

- [`astar.py`](src/follow_me_planner/astar.py): baseline and improved grid planning
- [`dwa.py`](src/follow_me_planner/dwa.py): DWA-style local trajectory evaluation
- [`tests/`](tests): reachability, collision-safety, and regression tests

```bash
python -m unittest discover -s tests -v
```

## Scope and limitations

- LiDAR-IMU mapping and AMCL localization were studied in ROS/RViz simulation, but are not used as headline physical evidence in this repository.
- Visual target recognition was not fully integrated with the complete navigation pipeline.
- Physical tests were conducted mainly in campus indoor and corridor environments rather than a crowded retail environment.
- The public repository does not reproduce the complete historical ROS system or the physical experiments.

**Project:** Undergraduate Innovation Training Project, Hefei University of Technology · **Period:** Apr 2025–Apr 2026
