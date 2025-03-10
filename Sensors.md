[Source Code](https://github.com/beaver-auv/robosub/blob/main/hardware/sensors.py)
```python
from ezauv.hardware import SensorInterface, DepthInterface, ImuInterface
```

ezauv adds an interface for two types of sensors by default: IMUs and depth sensors. More can be added, but these have built-in functionality to make development easier.
### Sensor Interface
IMUs and depth sensors are accessed through the SensorInterface wrapper object. It can be initialized by passing in a depth and IMU interface object:
```python
sensors = SensorInterface(imu=..., depth=...)
```
They have an `overview() -> None` method, which calls the method of the same name on the held imu and depth objects, and an `initialize() -> None` method which also calls the imu and depth sensor's equivalent method. The SensorInterface holds a [logger](https://github.com/beaver-auv/ezauv/wiki/Logger).

## Sensors
Both sensor objects are abstract classes which must be overridden to be used in code. They both hold loggers, and have an `initialize() -> None` method and an `overview() -> None` method which should use the logger to log any important info about the connected sensors (eg. any problems, what model, etc.).

### Depth Sensor
The depth sensor is the simpler class, and only has one other method to be overridden: `get_depth() -> float`. It should be self explanatory, it should return the depth of the sub at the current time as read by the depth sensor.

### IMU
The IMU needs more code; it should have two methods,
```python
get_rotation() -> np.quaternion
get_accelerations() -> np.ndarray
```
Like the rest of the code, np.quaternion comes from the numpy-quaternion package. `get_accelerations` should return the current acceleration in a numpy array as `[accel.x, accel.y, accel.z]`.
