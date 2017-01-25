This page will explain some concepts in the field of analytical geometry, and also how these concepts was structured in the code.

The focus here will be the collision of objects. If you skipped the [movement part](https://github.com/luanorlandi/Swift-Space-Battle/wiki/Analytical-Geometry:-Movement), please return there. Some subjects will appear again, but concepts will not be repeated.

# Rectangle

Rectangles are polygons with 4 vertices. To represent one, we can just store all these vertices positions, and for this we may use 4 vectors to create 1 rectangle.

![Fail to load image :(](https://github.com/luanorlandi/Swift-Space-Battle/blob/master/wiki/rectangle1.png)

But there is a better way to do it, just using 2 vectors.

## Creating rectangles

Storing one vertex and the rectangle's center position is enough to represent one. It can be any vertex, but to maintain a pattern we will always save the top right vertex position.

However, the vertex position can't be in reference to the origin, but to the rectangle's center. See the imagine below:

![Fail to load image :(](https://github.com/luanorlandi/Swift-Space-Battle/blob/master/wiki/rectangle2.png)

The three other vertices can be obtained by changing the signal in each coordinate.

Maybe you are still not convinced that storing 2 vectors instead of 4 can be a better approach, because the first way (4 vectors) looks more simple.

Imagine a object moving and that rectangle it's his box collision. The first approach requires that all 4 vectors be updated each time the object moves. The second approach requires that just 1 be updated, the rectangle's center (remember that the top right vector is in reference to the center, so we don't need to update it).