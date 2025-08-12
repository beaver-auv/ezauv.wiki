[Source Code](https://github.com/beaver-auv/ezauv/blob/main/ezauv/auv.py)
```python
from ezauv import AUV
```

ezauv provides an AUV object, a class which provides an easy interface for most of the functionality of the library. It takes in two required parameters: a [MotorController](https://github.com/beaver-auv/ezauv/wiki/Motor-Controller) object and a [SensorInterface](https://github.com/beaver-auv/ezauv/wiki/Sensors) object. Optionally, it also accepts two booleans to decide whether the held [Logger](https://github.com/beaver-auv/ezauv/wiki/Logger) should log to console and/or file, an 'emergency kill' Callable which should be used in case the library's built-in kills aren't effectively stopping the motors, a Clock object if you don't want to use real time, and a refresh rate which decides how often the sub should update the motors (defaulting to 0.01 seconds, or 10 milliseconds). A boolean 'lock_to_yaw' can also be passed in. If true, it will enforce that global rotations will be restricted to yaw rotations (if the sub is rotated on non-yaw axes, global AccelerationState objects will still only care about yaw) and it will also enforce that the DeadzoneOptimizer will not change the angular acceleration of non-yaw rotation axes. This means that, no matter what, the sub will never rotate around axes (except for yaw) unless it is explicitly told to. This is usually a good idea to set to true, as if some part of code/sensors fails your sub may begin moving unpredictably and you don't want your sub to be uncontrollably rolling/pitching. If your sub needs roll/pitch, just be careful with it; you can also change this setting during runtime by setting `auv.lock_to_yaw`.
```python
AUV(
    motor_controller: MotorController,     # the object to control the motors with
    sensors: SensorInterface,              # the interface for sensor data
    pin_kill: Callable = lambda: None,     # an emergency kill function; should disable all motors via pins
    clock: Clock = Clock(),                # the clock to use for timing
    refresh_rate: float = 0.01,            # the rate at which the AUV updates its state
    logging: bool = False,                 # whether to save log to file
    console: bool = True,                  # whether to print log to console
    lock_to_yaw: bool = False              # whether to lock the AUV to only the yaw rotation axis in global space
)
```

The AUV object provides three methods. Firstly, the `travel_path(mission: Path) -> None` method allows you to input a [Path](https://github.com/beaver-auv/ezauv/wiki/Mission#paths) object to be run on the sub. It will automatically follow each task to completion, and then kill its motors. 

In that same vein, it has a method `kill() -> None` which sets all motors to 0 power. It does not run an optimization step or apply subtasks, it just directly sets motors to 0. **Keep in mind that this does not end the current path, so if this is called the AUV may afterwards reactivate its motors and continue if it is not stopped.**

Finally, the `register_subtask(subtask)` method can be used to register a [Subtask](https://github.com/beaver-auv/ezauv/wiki/Mission#subtasks) to be run each time the AUV updates its wanted direction. The returned direction vector will be added to the initial direction vector returned by the current Task of the held Path.