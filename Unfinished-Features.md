Need work to do? Here are some things that need to get done but aren't yet:

- [x] **important** I think the whole motor controller / deadzone optimizer doesn't actually follow the equations they're supposed to
- [ ] It might be worth looking into a different quaternion library.
- [ ] We need a 3D simulation, and the current 2D simulation sucks. [Link to the simulation here](https://github.com/beaver-auv/ezauv/tree/main/ezauv/simulation).
- [ ] The whole SensorInterface part of the code doesn't really make sense. It's a wrapper but it adds like no functionality, and it's actually hurtful to the code because it means that you need a fake depth sensor / imu in the code if you don't have one because it needs them to function even though the rest of the code works fine without it. Needs to be reworked. [Link to the sensors here](https://github.com/beaver-auv/ezauv/blob/main/ezauv/hardware/sensor_interface.py).
- [ ] The code shouldn't be using Gurobi, even if we can use it free because we're a school it's still gonna be a pain when we eventually need to start swapping around licenses and stuff. [Link to the solver here](https://github.com/beaver-auv/ezauv/blob/main/ezauv/hardware/motor_controller.py).
- [ ] Maybe a different format for logger saved file? Feels like CSV might fit, but needs more research. [Link to logger code here](https://github.com/beaver-auv/ezauv/blob/main/ezauv/utils/logger.py).
- [ ] Go through the code and just add types to stuff, it makes it so much easier to use
- [ ] The whole thing of classes having a log method that gets overwritten is weird, change that
- [ ] There should be some sort of class to hold all the acceleration stuff, it's weird to just have [ax, ay, az, rx, ry, rz] with no explanation

Todo for next update:
- [ ] Integrate AccelerationState
- [ ] Document AccelerationState
- [ ] Review new simulation
- [ ] Set simulation as optional dependency
- [ ] Document simulation
- [ ] Remake sensors, integrate them into the code
- [ ] Document new sensor stuff

Probably more stuff to be added...