This is the final page. All analytical geometry concepts has been covered, from now  we will apply them in the game.

Some of the code show here will not be the same in the game, details that may increase complexity and difficulty to understand what is happening.

# Movement

Each ship in the game, including the player, moves with different movements. This difference is caused only by speed and acceleration different from each other. They are determined by the player input or AI.

With the speed and acceleration defined, the below method is applied in each update cycle of the game:

```lua
function Ship:move()
	-- define deceleration
	if self.acc.x == 0 and self.spd.x > 0 then self.acc.x = -self.dec end
	if self.acc.x == 0 and self.spd.x < 0 then self.acc.x = self.dec end
	if self.acc.y == 0 and self.spd.y > 0 then self.acc.y = -self.dec end
	if self.acc.y == 0 and self.spd.y < 0 then self.acc.y = self.dec end

	-- check if exceed maximum acceleration
	if self.acc:norm() > self.maxAcc then
		self.acc:normalize()
		self.acc.x = self.acc.x * self.maxAcc
		self.acc.y = self.acc.y * self.maxAcc
	end
	
	-- define speed
	self.spd:sum(self.acc)
	
	-- check if speed is almost zero
	if self.spd.x < self.minSpd and self.spd.x > -self.minSpd then self.spd.x = 0 end
	if self.spd.y < self.minSpd and self.spd.y > -self.minSpd then self.spd.y = 0 end
	
	-- check if exceed maximum speed
	if self.spd:norm() > self.maxSpd then
		self.spd:normalize()
		self.spd.x = self.spd.x * self.maxSpd
		self.spd.y = self.spd.y * self.maxSpd
	end
	
	-- define position
	self.pos:sum(self.spd)
	
	self.sprite:setLoc(self.pos.x, self.pos.y)
end
```

The first part of the code define deceleration, in the case for the ship has no acceleration (even though space doesn't have resistance to cause this, in a game like this is necessary, otherwise it would be complicated to play).

After this comes what we learn before, we normalize the acceleration vector to avoid a ship to move faster than it should. So, with the acceleration properly defined, we set the ship's speed with a simple sum of vectors.

The minimum speed is set to avoid small speeds, as a result of [floating operations](https://en.wikipedia.org/wiki/Floating_point) (you may have see bugs in games like this when a character slowly moves to a direction, without any input).

Maximum speed is also normalized, regardless if we have already fixed acceleration we may still have some ships don't use acceleration, for example one that has a constant movement, but is not the case for this game.

On the last lines, we set ship's position with a sum of vectors. The ship will move in the direction of the speed.

The vector position is just a object's class we have given to the game. The engine will move the ship, which is a sprite in the screen, by setting it's location, with setLoc() function.

# Collision