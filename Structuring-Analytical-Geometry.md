This page will some concepts in the field of analytical geometry, and also how these concepts was structured in the code.

# Vector

A vector indicates where a point is the space, in a reference to the origin (0, 0). As the game is 2D, it will have the x and y coordinates.

![V = (x, y)](https://github.com/luanorlandi/Swift-Space-Battle/blob/master/wiki/vector.png)

## Creating vectors

The following code creates some vector.

```lua
Vector = {}
Vector.__index = Vector

function Vector:new(a, b)
	local V = {}
	setmetatable(V, Vector)
	
	V.x = a
	V.y = b
	
	return V
end

local position = Vector:new(1, -2)
local speed = Vector:new(2, 1)
local size = Vector:new(3, 3)
```

The game world have the origin in the window center. So these vectors might say that something is at the position of 1 unit up and 2 units left (the unit will be explained later), with the speed of 2 units up and 1 unit right and size of 3 units.

## Sum of vectors

Adding a vector with another one can very useful, like move something with the position, or update speed with acceleration.

```lua
function Vector:sum(b)
	self.x = self.x + b.x
	self.y = self.y + b.y
end

local position = Vector:new(1, -2)
local speed = Vector:new(2, 1)
local acceleration = Vector:new(-1, 0)

position:sum(speed) -- position is now (3, -1)
speed:sum(acceleration) -- speed is now (1, 1)
```

## Norm and normalization

Norm assigns a strictly positive length or size to a given vector. Norm is calculated with the following formula:

![||V|| = square_root(x²+y²)](https://github.com/luanorlandi/Swift-Space-Battle/blob/master/wiki/norm.png)

Normalization

![W = 1 / ||v||](https://github.com/luanorlandi/Swift-Space-Battle/blob/master/wiki/normalization.png)