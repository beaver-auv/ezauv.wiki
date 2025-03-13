[Source Code](https://github.com/beaver-auv/ezauv/tree/main/ezauv/simulation)

```python
from ezauv.simulation import Simulation
```

ezauv provides a simple 2D simulation to help test your program. The shape of the simulated AUV is a square.

# Simulation Core

The simulator is created by instantiating a `Simulation` object. The object expects all the information about the AUV, so that it can simulate it:
```python
Simulation(motor_locations, motor_directions, inertia, bounds, deadzone)
```
As the simulations is 2D, the motors' locations and directions are both expected to be 2D as well. The bounds and deadzones, as defined in the motor controller, should be a list with a pair per-motor in the format (least, greatest). Inertia is a scalar number and I honestly don't remember what it means so just put 1/6 for now because that's what works

To run the simulation, the `simulate(time)` function should be called. It runs the simulation over `time` seconds, assuming the motor thrusts stay constant over that time. To change the motor thrusts, either the `set(index, speed)` method should be used, to set the motor at `index` to `speed`, or the `update_motor_speeds(speeds)` method should be used to set all motors to their respective speed in list `speeds`. An important note is that the `set` function keeps the bounds and deadzones in mind, but `update_motor_speeds` does not.

## Simulation Subtask

To simulate continuously, the Simulate [subtask](https://github.com/beaver-auv/ezauv/wiki/Mission) can be added to an AUV object. This will run the simulate method between every motor update.

## Rendering

To render the simulation once it has been finished, the `render` method can be called. This method will, using pygame, render a simple animation of the simulation.

# Simulated Hardware Interfaces

The AUV and Motor objects expect some inputs to the hardware (sensors and motors), so the Simulation object provides simulated versions. To create an IMU object, the `imu(dev)` method can be used. This will return a simulated ImuInterface object with deviation between (-dev, dev). To create a depth sensor object, `depth(dev)` can be called, but it currently has no use as the simulation is 2D.

To get the method to set a specific motor to a specific speed, as required by the Motor object, the `set_motor(index)` method should be called. It returns a function `set(speed)` to set the motor at `index` to `speed`.