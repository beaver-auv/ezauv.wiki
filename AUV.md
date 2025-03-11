[Source Code](https://github.com/beaver-auv/ezauv/blob/main/ezauv/auv.py)
```python
from ezauv import AUV
```

ezauv provides an AUV object, a class which provides an easy interface for most of the functionality of the library. It takes in five parameters: a [MotorController](https://github.com/beaver-auv/ezauv/wiki/Motor-Controller) object, a [SensorInterface](https://github.com/beaver-auv/ezauv/wiki/Sensors) object, and two booleans to decide whether the held [Logger](https://github.com/beaver-auv/ezauv/wiki/Logger) should log to console and/or file. It also optionally accepts an 'emergency kill' function, which should be used in case the library's built-in kills aren't effectively stopping the motors.
```python
AUV(motor_controller: MotorController, sensors: SensorInterface, pin_kill: Callable, logging: bool = False, console: bool = True)
```

The AUV object provides three methods. Firstly, the `travel_path(mission: Path) -> None` method allows you to input a [Path](https://github.com/beaver-auv/ezauv/wiki/Mission#paths) object to be run on the sub. It will automatically follow each task to completion, and then kill its motors. 

In that same vein, it has a method `kill() -> None` which sets all motors to 0 power. It does not run an optimization step or apply subtasks, it just directly sets motors to 0. **Keep in mind that this does not end the current path, so if this is called the AUV may afterwards reactivate its motors and continue if it is not stopped.**

Finally, the `register_subtask(subtask)` method can be used to register a [Subtask](https://github.com/beaver-auv/ezauv/wiki/Mission#subtasks) to be run each time the AUV updates its wanted direction. The returned direction vector will be added to the initial direction vector returned by the current Task of the held Path.