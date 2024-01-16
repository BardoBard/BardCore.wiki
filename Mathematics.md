In order to get familiar with the mathematics used in raytracing, I've designed this step by step guide in understanding
the linear algebra. \
We'll talk about the mathematics in 3D/4D space.

Refer to the examples at the bottom of the page for more intuitive understanding.

# [Generic 3D object](https://github.com/BardoBard/BardCore/blob/master/BardCore/include/BardCore/interfaces/dimension3.h)

Let's start with definitions again:

$$
\vec{v} =
\begin{bmatrix}
x \\
y \\
z \\
\end{bmatrix}
$$

This is a 3D object, it has 3 components, x, y and z. As you can see, we write vectors with a little arrow on top of the
name.

Usually with 3D objects we use $\mathbb{R}^3$, which means that the components are real numbers, but also in 3D space. \
I'll be using the notation $\mathbb{R}^3$ a lot, so it's important to understand what it means.

## [3D addition](https://github.com/search?q=repo%3ABardoBard%2FBardCore+path%3A**%2Fdimension3.h+operator%2B&type=code)

We can add $\mathbb{R}^3$ together, this is called addition. Here the $x_1$ $y_1$ $z_1$ get added to $x_2$ $y_2$ $z_2$
respectively.

$$
\vec{v}_1 + \vec{v}_2 = \vec{v}_3 \Leftrightarrow
\begin{bmatrix}
x_1 \\
y_1 \\
z_1 \\
\end{bmatrix} +
\begin{bmatrix}
x_2 \\
y_2 \\
z_2 \\
\end{bmatrix} =
\begin{bmatrix}
x_1 + x_2 \\
y_1 + y_2 \\
z_1 + z_2 \\
\end{bmatrix}
$$

## [3D subtraction](https://github.com/search?q=repo%3ABardoBard%2FBardCore+path%3A**%2Fdimension3.h+operator-&type=code)

We can also subtract $\mathbb{R}^3$ from each other, this is called subtraction.

$$
\vec{v}_1 - \vec{v}_2 = \vec{v}_3 \Leftrightarrow
\begin{bmatrix}
x_1 \\
y_1 \\
z_1 \\
\end{bmatrix} +
\begin{bmatrix}
x_2 \\
y_2 \\
z_2 \\
\end{bmatrix} =
\begin{bmatrix}
x_1 - x_2 \\
y_1 - y_2 \\
z_1 - z_2 \\
\end{bmatrix}
$$

## [3D multiplication](https://github.com/search?q=repo%3ABardoBard%2FBardCore+path%3A**%2Fdimension3.h+operator*&type=code)

An $\mathbb{R}^3$ can't be multiplied by another $\mathbb{R}^3$, there is no definition for that. \
However, we can multiply an $\mathbb{R}^3$ by a number, this number is called a scalar.

$$
\vec{v}_1 * n =
\begin{bmatrix}
x_1 \\
y_1 \\
z_1 \\
\end{bmatrix} * n =
\begin{bmatrix}
x_1 * n \\
y_1 * n \\
z_1 * n \\
\end{bmatrix}
$$

## [3D division](https://github.com/search?q=repo%3ABardoBard%2FBardCore+path%3A**%2Fdimension3.h+operator/&type=code)

Just like multiplication, we have to use scalar division.

$$
\frac{\vec{v}_1}{n} =
\begin{bmatrix}
x_1 \\
y_1 \\
z_1 \\
\end{bmatrix} / n =
\begin{bmatrix}
\frac{x_1}{n} \\
\frac{y_1}{n} \\
\frac{z_1}{n} \\
\end{bmatrix}
$$

# [Vector operations](https://github.com/BardoBard/BardCore/blob/master/BardCore/include/BardCore/math/vector3d.h)

Vectors, like mentioned before, start at the origin points to a position in space. \
Vectors are written with a little arrow on top of the name, like this: $\vec{v}$.

## [Magnitude/Length](https://github.com/search?q=repo%3ABardoBard%2FBardCore+path%3A**%2Fvector3d.h+length&type=code)

Vectors have a few operations that are unique to them. \
One of them is calculating the magnitude of a vector, this is also called the length of a vector.

The magnitude of a vector is always a positive number.

$$
||\vec{v}|| = |\vec{v}| =
\sqrt{x^2 + y^2 + z^2}
$$

Sometimes you'll see the magnitude of a vector written with double bars, this is just a different notation. \
I'll be using the single bar notation, but it's important to know that they mean the same thing.

An optimization that can be done is to square the magnitude of a vector to avoid using the square root function.

$$
||\vec{v}||^2 = |\vec{v}|^2 =
x^2 + y^2 + z^2
$$

## [Normalization](https://github.com/search?q=repo%3ABardoBard%2FBardCore+path%3A**%2Fvector3d.h+normalize&type=code)

Now that we know how to calculate the magnitude of a vector, we can normalize a vector.

Normalization is the process of making a vector have a magnitude of 1, yet the same direction. \
It will result in a vector with length 1, this is used for calculating the angle between two vectors, and a lot more
which we'll see later.

A normalized vector is also called a unit vector, and is written with a little hat on top of the name, like this:
$\hat{v}$.

$$
\hat{v} =
\frac{\vec{v}}{|\vec{v}|} =
\frac{\vec{v}}{\sqrt{x^2 + y^2 + z^2}} =
\begin{bmatrix}
\frac{x}{\sqrt{x^2 + y^2 + z^2}} \\
\frac{y}{\sqrt{x^2 + y^2 + z^2}} \\
\frac{z}{\sqrt{x^2 + y^2 + z^2}} \\
\end{bmatrix}
$$

## [Dot product](https://github.com/search?q=repo%3ABardoBard%2FBardCore+path%3A**%2Fvector3d.h+dot&type=code)

The dot product is a way to calculate the angle between two vectors. \
The dot product is also called the scalar product.

The result of the dot product is a number between -1 and 1.

| Dot product | Definition                       | Explanation                                                         |
|-------------|----------------------------------|---------------------------------------------------------------------|
| 1           | $\vec{v}_1 \parallel \vec{v}_2$  | This means that the vectors are pointing in the same direction.     |
| 0           | $\vec{v}_1 \perp \vec{v}_2$      | This means that the vectors are perpendicular to each other.        |
| -1          | $\vec{v}_1 \parallel -\vec{v}_2$ | This means that the vectors are pointing in the opposite direction. |

$$
\vec{v}_1 \cdot \vec{v}_2 = \vec{v}_3 =
\begin{bmatrix}
x_1 \\
y_1 \\
z_1 \\
\end{bmatrix} \cdot
\begin{bmatrix}
x_2 \\
y_2 \\
z_2 \\
\end{bmatrix} =
x_1 * x_2 + y_1 * y_2 + z_1 * z_2
$$

The notation is a literal dot sign, not a multiplication sign. \
The dot product is a scalar, meaning that it's a number, not a vector.

Dot product is sometimes written as $(\vec{v}_1 , \vec{v}_2)$ where $(\vec{v}_1 , \vec{v}_2).

## [Cross product](https://github.com/search?q=repo%3ABardoBard%2FBardCore+path%3A**%2Fvector3d.h+cross&type=code)

The cross product is a way to calculate a vector that is perpendicular $\perp$ (90 degrees) to two other vectors. \
Naturally this means that the cross product is a vector.

$$
\vec{v}_1 \times \vec{v}_2 = \vec{v}_3 =
\begin{bmatrix}
x_1 \\
y_1 \\
z_1 \\
\end{bmatrix} \times
\begin{bmatrix}
x_2 \\
y_2 \\
z_2 \\
\end{bmatrix} =
\begin{bmatrix}
y_1 * z_2 - z_1 * y_2 \\
z_1 * x_2 - x_1 * z_2 \\
x_1 * y_2 - y_1 * x_2 \\
\end{bmatrix}
$$

You can see the notation is a literal cross sign.

## [Angle between vectors](https://github.com/search?q=repo%3ABardoBard%2FBardCore+path%3A**%2Fvector3d.h+angle&type=code)

Now that we know how to calculate the dot product, we can calculate the angle between two vectors. \
The angle between two vectors is the same as the angle between two lines.

$$
\theta_{rad} = \cos^{-1}(\hat{v}_1 \cdot \hat{v}_2) =
\cos^{-1}(\frac{\vec{v}_1}{|\vec{v}_1|} \cdot \frac{\vec{v}_2}{|\vec{v}_2|})
$$

Here theta $\theta$ is in radians, we can also calculate the angle in degrees $\degree$.

$$
\theta\degree = \theta_{rad} * \frac{180}{\pi}
$$

That being said, these are slow operations, it's better to use a dot product to calculate the angle between two vectors. \
Which we've already seen, just make sure to normalize the vectors first.

$$
\hat{v}_1 \cdot \hat{v}_2
$$

Where $\theta \Rightarrow \lbrace-1, \leq \theta, \leq 1\rbrace$ like mentioned in [dot product](#dot-product).