# Project scope and evidence

## Documented project work

- Five-member Undergraduate Innovation Training Project completed at Hefei University of Technology.
- ROS-based system integrating UWB target sensing, global-local planning, embedded chassis control, and an Ackermann-steering platform.
- Improved A* and adaptive DWA studies covering planning efficiency, path smoothness, and obstacle avoidance.
- Variable-step Kalman filtering for UWB target-state stabilization.
- Physical evaluation covering repeated navigation, target following, trajectory stability, and obstacle avoidance.

## Simulation and physical evidence

- LiDAR-IMU mapping and AMCL localization were studied in ROS/RViz simulation.
- The public physical evidence focuses on UWB target sensing, path planning, motion execution, and repeated indoor trials.
- The excluded proposal-stage RViz image is not used as proof of mapping by the physical project vehicle.

## Public repository scope

- Baseline and improved eight-connected A* planning.
- Goal-oriented direction screening, obstacle-aware heuristic weighting, and redundant-node removal.
- Compact DWA-style local trajectory evaluation.
- Regression tests for reachability, collision safety, and local-planner output.

The Python implementation is a readable reconstruction of the planning concepts. It is not presented as the original ROS workspace or as a reproduction of every historical experiment.
