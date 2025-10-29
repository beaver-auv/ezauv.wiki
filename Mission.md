[Source Code](https://github.com/beaver-auv/ezauv/blob/main/ezauv/mission/mission.py)
```python
from ezauv.mission import Task, Subtask, Path
from ezauv.mission.tasks.main import AccelerateVector, RunFunction
from ezauv.mission.tasks.subtasks import HeadingPID, Simulate
```

In ezauv, AUVs follow missions of tasks, and can have subtasks registered to them as well.

# Tasks

Each task represents a single objective for the AUV to follow. Tasks are abstract classes with three methods:

`name() -> str`, the name of the task.

`finished() -> bool`, whether the task has completed. This should be overridden and return True once this task is finished. For example, after a timer, or once it reaches its destination.

`update(sensors: dict) -> np.ndarray`, returns a wanted [AccelerationState](https://github.com/beaver-auv/ezauv/wiki/Acceleration-State) (or TotalAccelerationState), given the current [sensor data](https://github.com/beaver-auv/ezauv/wiki/Sensors) dictionary. It is run every timestep for the sub.

## Predefined Tasks

ezauv provides some basic tasks to help test your program:

### Accelerate Vector

The `AccelerateVector(vec, length)` task is a task to provide a constant acceleration vector, over `length` seconds. `vec` should include both positional and rotational acceleration, as noted in the [Motor Controller](https://github.com/beaver-auv/ezauv/wiki/Motor-Controller).

### Run Function

The `RunFunction(function)` task just runs a single function, and then completes.

# Paths

Paths are a list of Task objects, run in order on an AUV. They can be instantiated as `Path(task1, task2, task3, ...)`, with any number of tasks passed into the arguments.

# Subtasks

Subtasks are tasks which are registered to the AUV as a whole, not as part of a Path. They run at each update step, and add their direction vector to the current Task's outputted vector. They are also abstract classes, with two methods:

`name() -> str`, the name of the subtask.

`update(sensors) -> np.ndarray`, the wanted acceleration vector based on the current sensors. Added to the current Task object's wanted acceleration.

## Predefined Subtasks

ezauv also provides two pre-made subtasks:

### Heading PID

The `HeadingPID(wanted_heading, Kp, Ki, Kd)` subtask creates a PID object to try to match the heading (rotation around z-axis) to the initial `wanted_heading`.

### Simulate

The `Simulate(simulation)` subtask updates the given [simulation](https://github.com/beaver-auv/ezauv/wiki/Simulation) every timestep.