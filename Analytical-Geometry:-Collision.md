This page will explain some concepts in the field of analytical geometry, and also how these concepts was structured in the code.

The focus here will be the collision of objects. If you skipped the [movement part](https://github.com/luanorlandi/Swift-Space-Battle/wiki/Analytical-Geometry:-Movement), please return there. Some subjects will appear again, but concepts will not be repeated.

# Rectangle

Rectangles are polygons with 4 vertices. To represent one, we can just store all these vertices positions, and for this we may use 4 vectors to create 1 rectangle.

![Fail to load image :(](https://github.com/luanorlandi/Swift-Space-Battle/blob/master/wiki/rectangle1.png)

But there is a better way to do it, just using 2 vectors.

Storing one vertex and the rectangle's center position is enough to represent one. It can be any vertex, but to maintain a pattern we will always save the top right vertex position.

However, the vertex position can't be in reference to the origin, but to the rectangle's center. See the imagine below:

![Fail to load image :(](https://github.com/luanorlandi/Swift-Space-Battle/blob/master/wiki/rectangle2.png)

***
Note that the rectangle rotation is not considered in this way. We will only use rectangles with horizontal and vertical edges.
***

The three other vertices can be obtained by changing the signal in each coordinate.

Maybe you are still not convinced that storing 2 vectors instead of 4 can be a better approach, because the first way (4 vectors) looks more simple.

Imagine a object moving and that rectangle it's his box collision. The first approach requires that all 4 vectors be updated each time the object moves. The second approach requires that just 1 be updated, the rectangle's center (remember that the top right vector is in reference to the center, so we don't need to update it).

## Creating rectangles

With the vectors already defined, we can use them to create rectangles. See the code below:

```lua
Rectangle = {}
Rectangle.__index = Rectangle

function Rectangle:new(c, v)
	local R = {}
	setmetatable(R, Rectangle)
	
	R.center = Vector:new(c.x, c.y)
	R.size = Vector:new(v.x, v.y)
	
	return R
end

-- create 2 rectangles with the same shape, but different positions
local size = Vector:new(1, 2)
local A = Rectangle:new(Vector:new(1, 1), size)
local B = Rectangle:new(Vector:new(1, -2), size)
```

# Collision

Object collision in games is never calculated with the real object shape, this would result in a bad performance, because a user device can't handle so much calculations.

A very well know solution for this is use invisible objects handle the collision. This object have a much simple shape, like circles, triangles or rectangles.

Here we use rectangles. A collision can happen with a point or another rectangle.

## Rectangle with Point

To check a collision of a point with a rectangle we first need 2 vertices of the rectangle, the top right (PA) and bottom left (PB).

For the point be inside, it needs to be between the vertical edges (PA.x, PB.x) and horizontal edges (PA.y and PB.y). Look the image below:

![Fail to load image :(](https://github.com/luanorlandi/Swift-Space-Battle/blob/master/wiki/collisionPoint.png)

The code for this:

````lua
function Rectangle:pointInside(p)
	local PA = Vector:new(self.center.x + self.size.x, self.center.y + self.size.y)
	local PB = Vector:new(self.center.x - self.size.x, self.center.y - self.size.y)

	if PA.x > p.x and PB.x < p.x then
		if PA.y > p.y and PB.y < p.y then
			return true
		end
	end
	
	return false
end
```

## Rectangle with rectangle

To check a collision of a rectangle with another rectangle we first need 2 vertices of each rectangle, the top right (PA and PC) and bottom left (PB and PD).

For the rectangle have intersection, the rightmost vertical edges (PA.x and PC.x) must be higher than the leftmost vertical edges (PB.x and PD.x). The same for horizontal with the top (PA.y and PC.y) and bottom edges (PB.y and PD.y). Look the image below:

![Fail to load image :(](https://github.com/luanorlandi/Swift-Space-Battle/blob/master/wiki/collisionRectangle.png)

The result in code for this is similar to the point collision:

```lua
function Rectangle:intersection(b)
	local PA = Vector:new(self.center.x + self.size.x, self.center.y + self.size.y)
	local PB = Vector:new(self.center.x - self.size.x, self.center.y - self.size.y)
	
	local PC = Vector:new(b.center.x + b.size.x, b.center.y + b.size.y)
	local PD = Vector:new(b.center.x - b.size.x, b.center.y - b.size.y)

	if PA.x > PD.x and PB.x < PC.x then
		if PA.y > PD.y and PB.y < PC.y then
			return true
		end
	end
	
	return false
end
```