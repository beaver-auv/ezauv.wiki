[Source Code](https://github.com/beaver-auv/ezauv/blob/main/ezauv/hardware/motor_controller.py)
```python
from ezauv.hardware import Motor, MotorController
```

A key part of ezauv is the ability to transfer code between hardware surfaces with little to no changes to the code, and because of that it would obviously not be acceptable to have movement work by manually setting motors, as motor configurations change per-sub and would necessitate significant changes on each piece of hardware. To fix this, movement is controlled at the user-level by vectors, and based on the data passed into the motor controller ezauv turns these vectors into per-motor commands.

# Motors

A motor object defines the thrust vector and position of each motor, as well as the functions to set the motor to a specific value and initialize the given motor. The motor objects also take in two more parameters: the bounds, defining the highest and lowest points the motor can go (eg. -20% to 20%), and the deadzone, defining the range at which the motors begin to not be able to fully spin due to low power (eg. -10% to 10%). The full parameter list is as follows:
```python
Motor(thrust_vector: np.ndarray, position: np.ndarray, set_motor: Callable, initialize: Callable, bounds: Range, deadzone: Range
```
The thrust vector and position are both expected to be 3D arrays, and both functions are expected to not return any values. The Range objects are defined from Motor.Range, an inner class of Motor. They expect only 
```python
Motor.Range(bottom: float, top: float)
```

# Motor Controller

Once the motors are defined, the `MotorController` object 