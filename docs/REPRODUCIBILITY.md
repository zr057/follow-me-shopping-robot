# Reproducibility

## Public code

The repository contains dependency-free Python reference implementations of the A* and DWA planning methods.

### Requirements

- Python 3.10 or newer

### Run the tests

```bash
python -m unittest discover -s tests -v
```

The tests verify that:

- baseline and improved A* reach the goal;
- simplified paths remain collision-free;
- invalid start states are rejected; and
- the local planner returns a collision-free candidate.

These tests validate the public planning implementation. The reported physical metrics are drawn from the documented ROS-platform experiments.
