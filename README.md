# FollowMe: Autonomous Shopping Cart

## [View the complete project on my research portfolio](https://zr057.github.io/projects/follow-me-shopping-robot.html)

**An indoor follow-me mobile robot integrating multi-sensor localization, global-local path planning, autonomous following, and dynamic obstacle avoidance.**

[Research portfolio](https://zr057.github.io) · [中文](README_CN.md) · [Project facts](docs/PROJECT_FACTS.md) · [Reproducibility](docs/REPRODUCIBILITY.md) · [Sources](docs/SOURCES_AND_ATTRIBUTION.md)

<p align="center">
  <img src="assets/prototype/final-prototype.png" width="760" alt="Green folding-cart prototype with a mounted LiDAR">
</p>

The project began with the conversion of a conventional folding cart, including motorized drive installation, LiDAR mounting, embedded control, onboard computing, and ROS communication. The complete software workflow was then deployed on a dedicated Ackermann-steering mobile platform for repeatable physical validation.

**Original integrated system:** ROS distributed architecture, C++ sensor interfaces, STM32 chassis control, and MATLAB planning experiments.  
**Public repository:** a compact Python reference reconstruction that makes the A* and DWA planning logic readable and testable; it is not presented as the archived historical ROS source.

## Key results

| Evaluation item | Result |
|---|---:|
| Mean following distance | **1.39 m** |
| Intended following interval | **1.0–1.5 m** |
| Mean lateral offset | **0.012 ± 0.012 m** |
| Travel-distance error | **0.15 ± 0.07%** |
| Mean heading deviation | **1.9 ± 1.0°** |
| Trajectory roughness | **0.0384 → 0.0100 m** |

The final evaluation included nine UWB target trajectories and ten repeated navigation trials. Dynamic-obstacle tests demonstrated collision-free detouring and continued target following; no unsupported success-rate claim is used.

## Technical route

1. **Hardware integration:** onboard computer, STM32 controller, LiDAR, dual-base-station UWB, IMU, motor drivers, steering actuator, and wheel encoders.
2. **Mapping and localization:** LiDAR–IMU factor-graph mapping and LM-enhanced AMCL.
3. **Target positioning:** two vehicle-mounted UWB receivers and one target tag; AoA/PDOA provides relative bearing, ranging provides distance, and variable-step Kalman filtering stabilizes the target state.
4. **Global planning:** improved A* with direction screening, obstacle-aware heuristic weighting, and redundant-node removal.
5. **Local avoidance:** adaptive DWA balancing goal direction, obstacle clearance, speed, and global-route consistency.
6. **Motion control:** Ackermann steering and encoder-based closed-loop drive control.
7. **Physical validation:** repeated navigation, target-following, trajectory-stability, and obstacle-avoidance experiments.

## Experimental platform

| Module | Configuration | Function |
|---|---|---|
| Onboard computer | Jetson Orin NX Super 16GB | ROS and algorithm execution |
| Chassis controller | STM32F407VET6 | Motor and steering control |
| LiDAR | Leishen C16 | Mapping and obstacle sensing |
| UWB | DWM3220 dual-base-station system | Target distance and direction |
| IMU | ICM20948 | Attitude and motion estimation |
| Chassis | Ackermann-steering platform | Stable trajectory execution |
| Encoder | 500-line AB encoder | Wheel-speed feedback |
| Battery | 24 V, 6000 mAh | System power supply |

<p align="center">
  <img src="assets/prototype/final-mobile-platform.jpg" width="620" alt="Integrated Ackermann-steering mobile robot used for final validation">
</p>

| Indoor experiment layout | Static obstacle-avoidance test |
|---|---|
| <img src="assets/experiments/final-experiment-scene.jpg" width="420" alt="Integrated robot in the indoor experiment layout"> | <img src="assets/experiments/static-obstacle-avoidance.jpg" width="420" alt="Integrated robot performing a static obstacle-avoidance test"> |

## Planning algorithms

### Improved A* global planning

The global planner uses target-oriented direction screening, obstacle-density-based heuristic adjustment, and two-stage redundant-node removal. In the 45×45 grid environment:

| Metric | Change |
|---|---:|
| Explored nodes | **−51.98%** |
| Turning points | **−38.72%** |
| Cumulative turning angle | **−53.09%** |
| Average path length | **−1.26%** |

Explored nodes decreased from 785 to 202, runtime from 0.1321 s to 0.0473 s, and cumulative turning angle from 540° to 218.68°.

### Improved DWA local planning

The local planner adds a target-distance term and dynamically adjusts obstacle-avoidance weights. It prioritizes efficient forward motion in open space and increases safety and clearance weights near obstacles.

### Autonomous following

Front and rear UWB receivers obtain the target's relative direction and range. This layout extends directional coverage without presenting the two-receiver arrangement as three-anchor TOA trilateration. The filtered target state is passed to the global-local planning stack, while LiDAR-based local planning remains active for unexpected obstacles. Planned velocities are converted into steering and drive commands by the chassis controller.

## Physical validation

- **UWB filtering:** three walking routes repeated three times; MSE 0.0143 m², MAE 0.0938 m, maximum deviation 0.2847 m, and 73.04% trajectory-roughness reduction.
- **Repeated navigation:** ten trials between fixed start and target positions; centimeter-level mean lateral stability.
- **Target following:** mean distance 1.39 m, within the intended 1.0–1.5 m interval, with recovery after turning transients.
- **Dynamic obstacle avoidance:** collision-free detouring around a pedestrian while maintaining target tracking.

## My contribution

**Project lead · Path-planning development · System integration · Experimental analysis**

- Developed and refined the A* global-planning workflow.
- Participated in A* and DWA planner integration.
- Coordinated interfaces among localization, planning, and chassis-control modules.
- Organized simulation and physical experiments.
- Evaluated positioning, trajectory, and following performance.
- Managed project documentation and final presentation materials.

## Reference implementation

This repository includes a compact, testable reconstruction of the planning logic:

- [`astar.py`](src/follow_me_planner/astar.py): baseline and improved grid planning;
- [`dwa.py`](src/follow_me_planner/dwa.py): DWA-style local trajectory evaluation;
- [`tests/`](tests): path-safety and planner regression tests.

```bash
python -m unittest discover -s tests -v
```

The reconstruction makes the planning methods inspectable. It is not presented as recovered historical ROS source code.

## Project information

| Item | Description |
|---|---|
| Project | Multimodal Perception Autonomous Follow-Me Shopping Cart for Smart Retail |
| Program | Undergraduate Innovation Training Project, Hefei University of Technology |
| Period | April 2025 – April 2026 |
| Role | Project lead |
| Main responsibility | Path planning, system integration, and experimental analysis |

## Current limitations

- Visual target recognition was not fully integrated with the complete navigation pipeline.
- Tests were conducted mainly in campus indoor and corridor environments rather than a crowded supermarket.
- The archived folder does not include the original ROS packages, raw bags, chassis firmware, or complete demo video.
