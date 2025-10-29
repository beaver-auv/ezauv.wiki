[Source Code](https://github.com/beaver-auv/ezauv/blob/main/ezauv/acceleration_state.py)
```python
from ezauv import AccelerationState, TotalAccelerationState
```

As ezauv is meant to help port general paths based on acceleration states between different hardware surfaces, there must be a structured way to provide such acceleration states. ezauv accomplishes this with the AccelerationState object, which can define accelerations in either local or global coordinate spaces, and TotalAccelerationState, which defines the combined local and global accelerations.

# Acceleration States
AccelerationState represents a certain amount of acceleration, including both translational and rotational. Each state is either local (relative to where the sub is facing; there is a vector which represents 'forwards' no matter how the sub is facing) or global (absolute; there is a vector which represents 'north' no matter how the sub is facing).

It is instantiated as
```python
Accelerationstate(
    Tx=0, Ty=0, Tz=0,
    Rx=0, Ry=0, Rz=0,
    local: bool = None
```
None of the parameters must be set. If `local` remains unset, it will default to None, which evaluates to unspecified.

A few methods are provided:

### `rotation_obj() -> R`
Creates and returns a SciPy Rotation object from the current Euler rotation values, assuming x-y-z order.

### `rotate(rotation_obj: R) -> AccelerationState`
Returns a new AccelerationState object with a given SciPy Rotation object applied to both its translational and rotational component.

### `to_total() -> TotalAccelerationState`
Converts the AccelerationState object into a TotalAccelerationState object. If `local=true`, it represents the local part, otherwise it represents the global part.

### Addition
Two AccelerationState objects can be added using normal addition notation (`+`). If one is local and the other global, a TotalAccelerationState object is returned. Otherwise (including if one is unspecified) the values are directly added.

# Total Acceleration States
TotalAccelerationState objects represent both local and global acceleration. They are defined as
```python
TotalAccelerationState(
    local_acceleration: AccelerationState = None,
    global_acceleration: AccelerationState = None
)
```

They can be added with other TotalAccelerationState objects or with AccelerationState objects. They have one other method, `extract_acceleration(rotation: R) -> AccelerationState`. It first takes the global acceleration and transforms it into local space using the current rotation of the sub, and then returns a single local-space rotation representing the entire state. As it is dependent on the current rotation state, it is not valid for long periods of time and will quickly become unusable as the sub rotates more.