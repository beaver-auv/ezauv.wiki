[Source Code](https://github.com/beaver-auv/ezauv/blob/main/ezauv/hardware/sensor_interface.py)
```python
from ezauv.hardware import SensorInterface, Sensor
```

ezauv adds a general format Sensor for sensor data collection, and a single object SensorInterface which combines data into a usable output.

# Sensors
Sensor is an abstract class which must be overridden per-sensor type. Each subclass stores a [logger](https://github.com/beaver-auv/ezauv/wiki/Logger) and must define an `initialize() -> None` method and an `overview() -> None` method which should use the logger to log any important info about the connected sensors (eg. any problems, what model, etc.). Each subclass also must define a `get_data() -> dict[str, object]` function, which returns the data of the sensor. The data should be returned as a dictionary in the format `{name: data}`, e.g. `{"depth": 15.4, "density": 0.6}`. To provide rotation data, return a SciPy Rotation object under the key "rotation". Global rotations will automatically use this value.

# Sensor Interface
Sensor data is combined and accessed through the SensorInterface wrapper object. It can be initialized by passing in a list of sensors:
```python
sensors = SensorInterface(sensors: list[Sensor])
```
It has an `overview() -> None` and `initialize() -> None` which calls the equivalents on its stored sensors. It also has a function `get_data() -> dict[str, object]`, which returns the combined data of all stored sensors. If multiple sensors return data under the same key, which one is saved is arbitrary.