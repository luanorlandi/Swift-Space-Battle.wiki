This page will explain some concepts in the field of analytical geometry, and also how these concepts was structured in the code.

The focus here will be the movement of an object in the screen.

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

This can be made with simple function in Lua:

```lua
function Vector:norm()
	return math.sqrt((self.x)^2 + (self.y)^2, 2)
end
```

Note that the square root is calculated with function provided by math, a library already available in Lua.

Normalization gives a normalized vector with the size of 1.

![W = V / ||V||](https://github.com/luanorlandi/Swift-Space-Battle/blob/master/wiki/normalization.png)

The following function changes the vector to be normalized:

```lua
function Vector:normalize()
	local norm = self:norm()
	if norm ~= 0 then
		self.x = self.x / norm
		self.y = self.y / norm
	end
end
```

A vector with 0 in x and y can result in a null norm. So a division by 0 can occur. To avoid this, we check if norm is 0, if it is we don't need to alter the vector, it will be 0 in x and y.

```lua
speed = Vector:new(1, 1)
speed:normalize() -- approximately 0.701
```

This might not look useful, but imagine this situation:

When the user wants to move an object to the right, he press a key and the object receive a speed of 1 unit to the right. If he wants it to move up, the same thing happens with another key and a speed of 1 unit to top.

Now, if the user press both these keys, the object should receive a speed of 1 unit in each those directions, right?

Wrong! If this happens, the object will move faster than before, with a speed of approximately 1.4 units. The image below can better explain this situation:

![Fail to load image :(](https://github.com/luanorlandi/Swift-Space-Battle/blob/master/wiki/vectorNormalization.png)