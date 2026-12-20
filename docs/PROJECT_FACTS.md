# Technical summary

## System

- Five-member Undergraduate Innovation Training Project completed at Hefei University of Technology.
- ROS-based system integrating UWB target sensing, global-local planning, Gmapping-based environment mapping, embedded motion control, and a mobile-robot platform.
- MATLAB studies of improved A* and DWA fusion covering planning efficiency, path smoothness, and active obstacle avoidance.
- Variable-step Kalman filtering for UWB target-state stabilization.
- Physical evaluation covering repeated navigation, target following, trajectory stability, and obstacle avoidance.

## Evaluation

- Simulation covers static-grid planning and five dynamic driving scenarios.
- Physical tests cover environment mapping, autonomous navigation, static/dynamic obstacle avoidance, UWB target sensing, and repeated indoor trials.

## Planning code

- Baseline and improved eight-connected A* planning.
- Goal-oriented direction screening, obstacle-aware heuristic weighting, and redundant-node removal.
- Compact DWA-style local trajectory evaluation.
- Regression tests for reachability, collision safety, and local-planner output.
