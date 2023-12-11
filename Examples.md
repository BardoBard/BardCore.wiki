Here follow examples of the BardCore library.

---

Include the header file you need

```c++
#include <iostream>

#include <BardCore/math/vector3d.h>
```

This will allow you to use the vector3 class.

```c++
constexpr bardcore::vector3d v1(1, 2, 3);
constexpr bardcore::vector3d v2(4, 5, 6);
constexpr bardcore::vector3d v3 = v1 + v2;

std::cout << "new point: " << v3 << std::endl;
```

This will print out the vector (5, 7, 9) to the console.

***Note that most operations are constexpr, so the compiler will do the work at compile time.***

---

You can do many more operations on vectors, such as dot
product, cross product, normalisation, etc.

```c++
#include <BardCore/math/vector3d.h>
```

```c++
constexpr bardcore::vector3d v1(1, 2, 3);
constexpr bardcore::vector3d v2(4, 5, 6);

std::cout << "length: " << v1.length() << std::endl;
std::cout << "cross: " << v1.cross(v2) << std::endl;
std::cout << "normalize: " << v1.normalize() << std::endl;

std::cout << "dot: " << v1.dot(v2) << std::endl;

std::cout << "angle_dot: " << v1.angle_dot(v2) << std::endl;
std::cout << "angle_degrees: " << v1.angle_degrees(v2) << std::endl;
std::cout << "angle_radians: " << v1.angle_radians(v2) << std::endl;
```

---

You can also do operations on points.

```c++
#include <BardCore/math/point3d.h>
```

```c++
constexpr bardcore::point3d p1(1, 2, 3);
constexpr bardcore::point3d p2(4, 5, 6);

std::cout << "distance: " << p1.distance(p2) << std::endl;
std::cout << "distance_squared: " << p1.distance_squared(p2) << std::endl;
std::cout << "center: " << p1.center(p2) << std::endl;
std::cout << "vector: " << p1.get_vector(p2) << std::endl;
```

---

You're also able to add vectors to points, and points to vectors. This is useful for moving points around in space.

```c++
#include <BardCore/math/vector3d.h>
#include <BardCore/math/point3d.h>
```

```c++
constexpr bardcore::vector3d v1(1, 2, 3);
constexpr bardcore::point3d p1(4, 5, 6);
std::cout << "new point: "<< p1 + v1 << std::endl;
```

This will print out the point (5, 7, 9) to the console, which is the same as adding two points, but the vector is a
direction, not a position.

---

If you'd like to rotate a 3D object around an axis, you can use the quaternion class.

```c++
#include "BardCore/math/imaginary/quaternion.h"
#include <BardCore/math/point3d.h>
#include <BardCore/math/vector3d.h>
```

```c++
constexpr bardcore::point3d p1(1, 2, 3);
constexpr bardcore::vector3d v1(4, 5, 6);

const bardcore::point3d rotated_point = bardcore::quaternion::rotate( p1, v1, 90.f );

std::cout << "rotated point: " << rotated_point << std::endl;
```

Here we rotate the point (1, 2, 3) around a vector (4, 5, 6) by 90 degrees.

---

We can also mirror a 3D object around a vector.

```c++
#include <BardCore/math/imaginary/quaternion.h>
#include <BardCore/math/point3d.h>
#include <BardCore/math/vector3d.h>
```

```c++
constexpr bardcore::point3d p1(1, 2, 3);
constexpr bardcore::vector3d v1(4, 5, 6);

constexpr bardcore::point3d mirrored_point = bardcore::quaternion::mirror( p1, v1 );

std::cout << "mirrored point: " << mirrored_point << std::endl;
```

Here we mirror the point (1, 2, 3) around a vector (4, 5, 6).

---

A ray is a line that has a direction, distance and a position. We can use the ray class to do some useful calculations.

```c++
#include <BardCore/utility/ray.h>
#include <BardCore/math/point3d.h>
#include <BardCore/math/vector3d.h>
```

```c++
constexpr bardcore::point3d p1(1, 2, 3);
constexpr bardcore::vector3d v1(4, 5, 6);
constexpr float distance = 10.f;

constexpr bardcore::utility::ray ray(p1, v1, distance);

std::cout << "ray: " << ray << std::endl;

std::cout << "distance: " << ray.get_distance() << std::endl;
std::cout << "direction: " << ray.get_direction() << std::endl;
std::cout << "position: " << ray.get_position() << std::endl;

std::cout << "within_range length(5): " << ray.within_range(5) << std::endl;
std::cout << "within_range point(1,2,3): " << ray.within_range({1,2,3}) << std::endl;

// c++ 17 returns an optional, c++ 14 or lower returns a unique pointer
std::cout << "point (distance 5 from position): " << *ray.get_point(5) << std::endl;
```

---

You might encounter exceptions when using the library. These are thrown when you try to do something that is undefined.

```c++
#include <BardCore/math/imaginary/quaternion.h>
#include <BardCore/math/point3d.h>
#include <BardCore/math/vector3d.h>
```

```c++
try
{
    constexpr bardcore::point3d p1(1, 2, 3);
    constexpr bardcore::vector3d v1(0, 0, 0);

    constexpr bardcore::point3d mirrored_point = bardcore::quaternion::mirror( p1, v1 ); // will throw exception

    std::cout << "mirrored point: " << mirrored_point << std::endl; // code will never reach here
}
catch (const bardcore::exceptions::bard_exception& e)
{
    std::cout << "exception: " << e.what() << std::endl;
}
```
