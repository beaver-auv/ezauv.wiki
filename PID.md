[Source Code](https://github.com/beaver-auv/ezauv/blob/main/ezauv/utils/pid.py)

```python
from ezauv.utils import PID
```

ezauv provides a basic PID controller to help build tasks/subtasks. It is defined using
```python
PID(proportional, integral, derivative, wanted, interval = None)
```
A PID controller is a control system which tries to bring a value to a set point. This could be, for example, getting a heading as close as possible to the desired heading, or bringing the acceleration as close as possible to the desired acceleration. The first four parameters represent the PID gains and the set point. If you don't understand what that means, look at [what a PID controller is](https://en.wikipedia.org/wiki/Proportional%E2%80%93integral%E2%80%93derivative_controller). The fifth parameter, interval, defines the expected time between each call. If unset (as it is by default) it will just use the real time between each call, but if set to a number it will always assume every call was that long apart from the previous one. Using `interval` doesn't really make any sense for real runs, but it can be useful during testing when you don't want to actually wait.

To get the signal of the PID controller, the `signal(current)` method can be called, where `current` is the current value of the system (eg position, speed, angle). The signal represents the amount that the system should be changed by (eg acceleration, velocity, torque)