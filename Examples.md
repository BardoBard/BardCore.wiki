Here follow examples of the BardCore library.

---

## Introduction

Include the header file you need

```c++
#include <iostream>

#include <BardCore/math/vector3d.h>
```

This will allow you to use the vector3d class.

```c++
constexpr bardcore::vector3d v1(1, 2, 3);
constexpr bardcore::vector3d v2(4, 5, 6);
constexpr bardcore::vector3d v3 = v1 + v2;

std::cout << "new vector: " << v3 << std::endl;
```

This will print out the vector (5, 7, 9) to the console.

***Note that most operations are constexpr, so the compiler will do the work at compile time.***

---

## Vector

```c++
#include <BardCore/math/vector3d.h>
```

You can do many more operations on vectors, such as dot product, cross product, normalisation, etc.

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

// c++ 17 returns an optional, c++ 14 returns a unique pointer
std::cout << "reflection: " << *v1.reflection(v2) << std::endl;
```

---

## Point

```c++
#include <BardCore/math/point3d.h>
```

You can also do operations on points.

```c++
constexpr bardcore::point3d p1(1, 2, 3);
constexpr bardcore::point3d p2(4, 5, 6);

std::cout << "distance: " << p1.distance(p2) << std::endl;
std::cout << "distance_squared: " << p1.distance_squared(p2) << std::endl;
std::cout << "center: " << p1.center(p2) << std::endl;
std::cout << "vector: " << p1.get_vector(p2) << std::endl;
```

---

## Dimensional algebra

```c++
#include <BardCore/math/vector3d.h>
#include <BardCore/math/point3d.h>
```

You're also able to add vectors to points, and points to vectors. This is useful for moving points around in space.

```c++
constexpr bardcore::vector3d v1(1, 2, 3);
constexpr bardcore::point3d p1(4, 5, 6);
std::cout << "new point: "<< p1 + v1 << std::endl;
```

This will print out the point (5, 7, 9) to the console, which is the same as adding two points, but the vector is a
direction, not a position.

---

## Math

```c++
#include <BardCore/math/math.h>
```

The math class has a lot of useful functions.

Almost all math functions have a constexpr and runtime implementation. The runtime uses std, the standard library.

```c++
constexpr double sqrt = bardcore::math::sqrt(4);
constexpr double pow = bardcore::math::pow(2, 3);
constexpr double sin = bardcore::math::sin(45673);
constexpr double cos = bardcore::math::cos(-23);
constexpr double tan = bardcore::math::tan(12);

std::cout << "constexpr sqrt(4): " << sqrt << "\n";
std::cout << "runtime sqrt(4): " << bardcore::math::sqrt(4) << "\n\n";

std::cout << "constexpr pow(2, 3): " << pow << std::endl;
std::cout << "runtime pow(2, 3): " << bardcore::math::pow(2, 3) << "\n\n";

std::cout << "constexpr sin(45673 rad): " << sin << "\n";
std::cout << "runtime sin(45673 rad): " << bardcore::math::sin(45673) << "\n\n";

std::cout << "constexpr cos(-23 rad): " << cos << "\n";
std::cout << "runtime cos(-23 rad): " << bardcore::math::cos(-23) << "\n\n";

std::cout << "constexpr tan(12 rad): " << tan << "\n";
std::cout << "runtime tan(12 rad): " << bardcore::math::tan(12) << "\n\n";

std::cout << "sign(-2): " << bardcore::math::sign(-2) << "\n"; //this is both constexpr and runtime
std::cout << "abs(-2): " << bardcore::math::abs(-2) << "\n"; //this is both constexpr and runtime
```

---

## Quaternion

```c++
#include <BardCore/math/imaginary/quaternion.h>
#include <BardCore/math/point3d.h>
#include <BardCore/math/vector3d.h>
```

If you'd like to rotate/mirror a 3D object around an axis, you can use the quaternion class.

```c++
constexpr bardcore::point3d p1(1, 2, 3);
constexpr bardcore::vector3d v1(4, 5, 6);

const bardcore::point3d rotated_point = bardcore::quaternion::rotate_degrees( p1, v1, 90.f );
constexpr bardcore::point3d mirrored_point = bardcore::quaternion::mirror( p1, v1 );

std::cout << "mirrored point: " << mirrored_point << std::endl; //or rotate 180 degrees
std::cout << "rotated point (90 degrees): " << rotated_point << std::endl;
```

Here we rotate the point (1, 2, 3) around a vector (4, 5, 6) by 90 degrees.

Mirroring a point is the same as rotating it 180 degrees.

---

## Ray

```c++
#include <BardCore/utility/ray.h>
#include <BardCore/math/point3d.h>
#include <BardCore/math/vector3d.h>
```

A ray is a line that has a direction, distance and a position. We can use the ray class to do some useful calculations.

```c++
constexpr bardcore::point3d p1(1, 2, 3);
constexpr bardcore::vector3d v1(4, 5, 6);
constexpr double distance = 10;

constexpr bardcore::utility::ray ray(p1, v1, distance);

std::cout << "distance: " << ray.get_distance() << std::endl;
std::cout << "direction: " << ray.get_direction() << std::endl;
std::cout << "position: " << ray.get_position() << std::endl;

std::cout << "within_range length(5): " << ray.within_range(5) << std::endl;
std::cout << "within_range point(1,2,3): " << ray.within_range({1,2,3}) << std::endl;

// c++ 17 returns an optional, c++ 14 returns a unique pointer
std::cout << "point (distance 5 from position): " << *ray.get_point(5) << std::endl;
```

---

## Light

```c++
#include <BardCore/utility/light.h>
#include <BardCore/math/point3d.h>
```

A light has a position and intensity. A light's energy decreases with distance.

```c++
constexpr bardcore::point3d light_position(1, 2, 3);
constexpr double intensity = 10;


constexpr bardcore::utility::light light(light_position, intensity);

std::cout << "light: " << light << std::endl;
std::cout << "inverse square law(10): " << light.inverse_square_law(10) << std::endl;

constexpr bardcore::point3d end(4,5,6);
std::cout << "inverse square law(4,5,6): " << light.inverse_square_law(end) << std::endl;
```

---

## Camera

```c++
#include <BardCore/utility/camera.h>
#include <BardCore/math/point3d.h>
#include <BardCore/math/vector3d.h>
```

Camera is used for rendering. It has a position, direction and field of view.

The camera also has a private screen generator, which is uses as a helper to shoot rays into the scene.

```c++
constexpr bardcore::point3d camera_position(1, 2, 3);
constexpr bardcore::vector3d camera_direction(0, 0, 1); // pointing upwards
constexpr unsigned int field_of_view = 90;
constexpr unsigned int width = 100;
constexpr unsigned int height = 100;
constexpr double distance = 100; // distance the ray will travel, this can be used later to check if the ray is out of range

constexpr bardcore::utility::camera camera(camera_position, camera_direction, width, height, field_of_view);

std::cout << "camera: " << camera << std::endl;
std::cout << "ray (0,0): " << camera.shoot_ray(0, 0, distance) << std::endl;
std::cout << "ray (50,50): " << camera.shoot_ray(50, 50, distance) << std::endl;
std::cout << "ray (99,99): " << camera.shoot_ray(99, 99, distance) << std::endl; // 99 is the max width and height
```

If you wish to render a scene, you can use the camera to shoot rays into the scene.

```c++
for (unsigned int i = 0; i < camera.get_screen_height(); i++)
    for (unsigned int j = 0; j < camera.get_screen_width(); j++)
    {
        // raytrace here for each pixel
        std::cout << "width " << j << " height " << i << std::endl;
    }
```

Here we loop through each pixel on the screen and shoot a ray into the scene.

---

## Exceptions

```c++
#include <BardCore/math/imaginary/quaternion.h>
#include <BardCore/math/point3d.h>
#include <BardCore/math/vector3d.h>
```

You might encounter exceptions when using the library. These are thrown when you try to do something that is undefined.

```c++
try
{
    constexpr bardcore::point3d p1(1, 2, 3);
    constexpr bardcore::vector3d v1(0, 0, 0);

    const bardcore::point3d mirrored_point = bardcore::quaternion::mirror( p1, v1 ); // will throw exception

    std::cout << "mirrored point: " << mirrored_point << std::endl; // code will never reach here
}
catch (const bardcore::exception::bard_exception& e)
{
    std::cout << "exception: " << e.what() << std::endl;
}
```
