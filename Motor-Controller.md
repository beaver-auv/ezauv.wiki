[Source Code](https://github.com/beaver-auv/ezauv/blob/main/ezauv/hardware/motor_controller.py)
```python
from ezauv.hardware import Motor, MotorController
```

A key part of ezauv is the ability to transfer code between hardware surfaces with little to no changes to the code, and because of that it would obviously not be acceptable to have movement work by manually setting motors, as motor configurations change per-sub and would necessitate significant changes on each piece of hardware. To fix this, movement is controlled at the user-level by vectors, and based on the data passed into the motor controller ezauv turns these vectors into per-motor commands.

# Motors

A motor object defines the thrust vector and position of each motor, as well as the functions to set the motor to a specific value and initialize the given motor. The motor objects also take in two more parameters: the bounds, defining the highest and lowest points the motor can go (eg. -20% to 20%), and the deadzone, defining the range at which the motors begin to not be able to start spinning due to insufficient power (eg. -10% to 10%) to overcome static friction. The full parameter list is as follows:
```python
Motor(thrust_vector: np.ndarray, position: np.ndarray, set_motor: Callable, initialize: Callable, bounds: Range, deadzone: Range)
```
The thrust vector and position are both expected to be 3D arrays, and both functions are expected to not return any values. The Range objects are defined from Motor.Range, an inner class of Motor. They expect only 
```python
Motor.Range(bottom: float, top: float)
```

# Motor Controller

Once the motors are defined, a `MotorController` object should be instantiated. The MotorController class solves for which Motor objects to turn on and at which speeds so it can reach a certain total acceleration vector. It has three parameters: a moment of inertia tensor (which can be created using the [inertia builder](https://github.com/beaver-auv/ezauv/wiki/Inertia-Builder)), a list of Motor objects, and a list of coefficients for the motors' polynomial thrust curve, in ascending order. Once created, the object has four outward-facing methods:

## Solve

The `solve(wanted_vector, rotation, lock_to_yaw=False)` method is the most important method of the MotorController class. Given a wanted acceleration vector (as a [TotalAccelerationState](https://github.com/beaver-auv/ezauv/wiki/Acceleration-State) or AccelerationState) and the current rotation of the sub (as a SciPy Rotation object), it returns a numpy array of motor speeds representing the speed each motor should go at to travel at that acceleration vector.

If the wanted_vector is not possible given the constraints on the motor speeds (this happens more often than you might think, as it also is required that the rotation stays at the set values), it will find the closest `wanted_vector` which is solvable and return the solution for that.

If `lock_to_yaw` is true, the optimizer will never make the sub accelerate in a way that would cause pitch or roll acceleration, no matter what. This means that you don't have to worry about losing your sub to an uncontrolled spin around the roll axis.

## Set Motors

The `set_motors(motor_speeds)` method is a comparatively simple method of the class. It takes in a numpy array of motor speeds and sets the motors to those speeds, where the first motor is set to the first speed in the array, the second motor to the second speed, etc. This is purposefully the same as the output of the `solve` method, meaning it can be easily chained with `set_motors(solve(wanted_vector, rotation))`. This method will **not** set a motor to the exact same speed it was previously set to, and will instead ignore the command. This is to avoid flooding motor-command buffers with identical commands, but it shouldn't have any real impact on the sub.

## Killed

The `killed()` method returns whether each of the previous sent motor speeds is close to (as defined by `np.isclose`) 0.

## Reset Optimizer

Each MotorController holds an optimizer object (DeadzoneOptimizer) which holds the motor data and inertia tensor as constant. If either must be changed (any motor data or any part of the inertia tensor), they should be set directly on the MotorController object (to either the attribute `.inertia` or `.motors`), and then the `reset_optimizer()` method should be called. 

# Deadzone Optimizer

**This is a part of the internal code, and isn't exposed to the user. This is more documentation for the inner parts of the library.**

When trying to find the right motor speeds to reach a total acceleration vector, you can model it as the weighted sum of the thrust vectors, where the weights represent the motor speeds:
```math
\displaystyle a_{1}\begin{bmatrix}
1\\
0\\
0
\end{bmatrix} +a_{2}\begin{bmatrix}
1\\
0\\
0
\end{bmatrix} +a_{3}\begin{bmatrix}
0\\
0\\
1
\end{bmatrix} +a_{4}\begin{bmatrix}
0\\
0\\
1
\end{bmatrix} =\begin{bmatrix}
2\\
0\\
1
\end{bmatrix}
```
(this example has four motors, two facing directly horizontal and two directly vertical. The target vector is 100% upwards and 200% forward.)

Similarly, to solve for the correct total angular acceleration, you can solve the per-motor angular acceleration, and then append that to the motors' vectors:

$`\displaystyle a_{1}\begin{bmatrix}
\tau _{1}\\
\alpha _{1}
\end{bmatrix} +a_{2}\begin{bmatrix}
\tau _{2}\\
\alpha _{2}
\end{bmatrix} +a_{3}\begin{bmatrix}
\tau _{3}\\
\alpha _{3}
\end{bmatrix} +a_{4}\begin{bmatrix}
\tau _{4}\\
\alpha _{4}
\end{bmatrix} =\begin{bmatrix}
\tau _{wanted}\\
\alpha _{wanted}
\end{bmatrix}`$

(Tau is thrust, alpha is angular acceleration, a is motor speed. Keep in mind tau and alpha are both 3-long vectors.)

This can be composed into just a normal matrix-vector problem:

$`\displaystyle \begin{bmatrix}
\tau _{1} & \tau _{2} & \tau _{3} & \tau _{4}\\
\alpha _{1} & \alpha _{2} & \alpha _{3} & \alpha _{4}
\end{bmatrix}\begin{bmatrix}
a_{1}\\
a_{2}\\
a_{3}\\
a_{4}
\end{bmatrix} =\begin{bmatrix}
\tau _{wanted}\\
\alpha _{wanted}
\end{bmatrix}`$

This matrix, from here out, is denoted as the motor matrix.

But, this ignores the problem that the motors have bounds and deadzones. Bounds can be added easily in a normal solver like least-squares, but deadzones are harder. To fix this, this problem is remade as a MIQP problem (mixed-integer quadratic programming).

Using Gurobi, the problem is formulated as the following:


$`\begin{gather*}
Continuous\ variables\ u_{n} ,\ and\ binary\ variables\ z_{n} \ and\ s_{n}\\
Motor\ matrix\ M\\
upper\ bounds\ b_{nu} ,\ lower\ bounds\ b_{nl}\\
upper\ deadzone\ d_{nu} ,\ lower\ deadzone\ d_{nl}\\
M_{0} =bound\ with\ the\ heighest\ absolute\ value=max( abs( b))\\
n=number\ of\ motors\\
\\
\\
u_{n} \geqslant z_{n} \cdot b_{nl}\\
u_{n} \leqslant z_{n} \cdot b_{nu}\\
The\ speeds\ should\ be\ in\ the\ range\ of\ the\ bounds,\ unless\ z=0,\ in\ which\ case\ u=0.\\
\\
\\
Mu=0\\
Ensure\ the\ matrix\ multiplication\ is\ true.\\
\\
\\
u_{n} -d_{nu} \cdot s_{n} +M_{0} \cdot ( 1-s_{n}) +M_{0}( 1-z_{n}) \geqslant 0\\
u_{n} -M_{0} \cdot s_{n} -d_{nl} \cdot ( 1-s_{n}) -M_{0}( 1-z_{n}) \leqslant 0\\
Enforces\ the\ speed\ should\ be\ in\ either\ the\ positive\ or\ negative\ side\ of\ the\ deadzone.\\
\\
Minimize\ \sum _{n=1}^{u} u_{n}^{2}
\end{gather*}`$

[Desmos version here](https://www.desmos.com/calculator/qu0hjrhjsz)

In this system, u is the motor speeds, z decides the motor speeds are zero, and s decides whether the speed is in the positive or negative bound.

You may notice it does not optimize to find the next best solution. To fix this, it can be turned into a two-step optimization process: first, replace the objective and Mu=0 constraint:
$`
\begin{gather*}
Mu+\epsilon =0\\
\\
Minimize\ \sum _{n=1}^{\epsilon } \epsilon _{n}^{2}
\end{gather*}
`$

Then, with epsilon as a constant, run the same optimizer with the objective

$`
\begin{equation*}
Minimize\ \sum _{n=1}^{u} u_{n}^{2}
\end{equation*}
`$