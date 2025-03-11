[Source Code](https://github.com/beaver-auv/ezauv/blob/main/ezauv/utils/inertia.py)

```python
from ezauv.utils import InertiaBuilder, InertiaGeometry, Sphere, HollowCylinder, Cuboid, InertiaBuilder
```

As part of ezauv's goal to make the overall code of one sub work on another sub, it needs to be sure that it won't accidently start spinning itself when trying to move, and it also needs to know how to spin itself when it wants to. To do this, it needs to understand the moment of inertia of the sub, which shows how mass is distributed around it. To find the moment of inertia tensor (a numpy matrix representing the moment of inertia), ezauv gives you access to a few generic geometries which can be used with an InertiaBuilder to create the general model of your sub. Alternatively, you can create your own geometries with the abstract InertiaGeometry class.

# Inertia Geometry

InertiaGeometry is an abstract class. When defined, each InertiaGeometry expects at least its mass as an integer and its center as a numpy array. The only method which must be overridden to create a subclass is the `inertia_tensor() -> np.ndarray` method, which should return a 3x3 numpy matrix representing the moment of inertia tensor of this geometry. InertiaGeometry also provides four methods to help create more advanced geometries by transforming the created inertia tensors:
```python
translate(inertia, displacement_vector)                 # translate the given inertia tensor by the given displacement vector
rotate(inertia, rotation_matrix)                        # rotate the given inertia tensor by the given rotation matrix
rotate_to_vector(inertia, current_facing, to_facing)    # rotate the given inertia tensor to face a new vector, given the vector it already faces
shift_center(inertia, new_center)                       # translate the inertia tensor to be centered at a new point
```
Each return a new inertia tensor.

ezauv also provides some pre-made geometries:

### Sphere

The Sphere geometry expects a mass, center, and radius.

### Hollow Cylinder

The HollowCylinder geometry expects a mass, center, inner radius (meaning the radius of the cut-out part of the cylinder), outer radius (meaning the radius of the entire cylinder), height, and facing (meaning the normal vector of the flat part of the cylinder)

### Cuboid

The Cuboid geometry expects a mass, center, width (x), height (y), and depth (z).

# Inertia Builder

To create the total moment of inertia tensor of your sub, each individual InertiaGeometry which is a part of your sub should be passed into the arguments of an InertiaBuilder. Then, call its method `moment_of_inertia() -> np.ndarray` to create the total moment of inertia of the sub. You can optionally also specify a `center` argument of the method, which defines the center of mass of the sub, but otherwise it is assumed to be [0, 0, 0].