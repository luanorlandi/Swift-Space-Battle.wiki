In this page you will quickly learn some basic concepts in Lua and programming in general.

You may skip if you like to or already have some knowledge in this field, but if you know nothing about programming, it's recommended to read this page.

Keep in mind that I'm not professional teacher or writer. You may learn better through other sources like the online book [Programming in Lua](https://www.lua.org/pil/contents.html)

You can try Lua without downloading anything, checkout the [demo](https://www.lua.org/cgi-bin/demo).

# Variable

To store data in memory we use variables. A Variable can contain anything: number, string (text), image... See the example below:

````lua
myVariable = 1 -- assign a number value to the variable

print(myVariable + 1) -- show to user the result of 1+1
```

Note the text in gray. The use of -- indicates a comment. Comments are ignored when the program run.

If we change the variable's value, the value stored before will be lost from the variable. The word lost might be the best word at this level of abstraction.

A string must be in quotes like "myString", otherwise the program will look for a variable with the label myString.

```lua
hello = "Hello World!" -- assign a string to the variable 

print(hello) -- Hello World!
print("hello") -- hello
```

A variable can store only type of value and a single one (one number or one string), unless it's a table.

## Table

A table is a structure to hold more one than value, and also more than one type. See this example:

```lua
myTable = {}
myTable[1] = 10
myTable[2] = 3.14
myTable[3] = "hello"
table.insert(myTable, "value inserted") -- add a fourth element
table.remove(myTable, 2) -- removes the second element(3.14) and wraps the table to remove the gap

print(#myTable) -- 3 (this give how much elements it's in the table)
print(myTable[1]) -- 10
print(myTable[2]) -- hello
print(myTable[3]) -- "value inserted"
print(myTable[4]) -- nil
```

When we try to access a value that has not been assigned yet, a nil value will be given.

# Conditional structure

We can check if something is equal, greater, less than something else. Any condition can be used in this, as long as the result can be true or false.

```lua
if 1 < 2 then
	print("Yes") -- this will be printed
else
	print("No way!") -- this will NOT be printed
end
```

The structure is always like this:

```lua
if --[[some condition here]] then
	-- if the condition is true, run everything inside here
else
	-- but if the condition is false, run everything inside here
end

-- continue normally running here
```

There are a lot of possible condition (==, <, >, <=, >=, ~=, true, false) and we can also put a combination. An AND or OR can combine conditions in the same IF:

```lua
if 2 <= 2 and 0 > 1 then
	print("Liar, zero is not greater than 1") -- this will NOT be printed
end
```

The ELSE structure is optional, we may not need it always.

# Repetition structure

To avoid repeating code, we use a repetition structure. Is just like a IF condition, but we run the code again until the condition is false.

```lua
while --[[some condition here]] do
	-- repeat this code
end
```

An simple example that counts from 10 to 1:

```lua
i = 10

while i > 0 do
	print(i)
	i = i - 1 -- decrease i value
end
```

A more common example, that show all elements in a table:

```lua
i = 1

while i <= #myTable do
	print(myTable[i]) -- show the element in myTable on index i
	i = i + 1 -- increase i value
end
```

# Function

Another way to avoid repeating code is creating functions:

```lua
function --[[function name here]](--[[function arguments (optional)]])
	-- function code
	return -- optional
end
```

We already used a function, print() is a function that is already available in Lua, but we can create our functions too. Here is an example of a function that sum 2 numbers:

```lua
function sum(a, b)
	c = a + b

	return c
end

-- after the function is defined, we can call it
result = sum(1, 2)
print(result) -- 3
```

If we printed  the value in c, instead of result, it would also print 3. This happens because all variables created are global by default. It is common to maintain what is inside a function, without been global.

```lua
function sum(a, b)
	local c = a + b

	return c
end

-- after the function is defined, we can call it
result = sum(1, 2) -- result is still global
print(c) -- nil
```

# Class

A class is a table, it has values of different types. 

To define a class, we need a constructor. The constructor is a function class (method) that returns the table with a object of that class (this is called a instance of a class).

```lua
MyAwesomeClass = {}
MyAwesomeClass.__index = MyAwesomeClass -- define the class

function MyAwesomeClass:new() -- constructor function
	local M = {} -- create a empty table
	setmetatable(M, MyAwesomeClass) -- define that the object is of this class

	M.attributte1 = 10
	M.attributte2 = "hello"
	M.attributte3 = 1.5

	return M -- return the object created
end
```

With the class defined, calling the constructor will give a object of that class:

```lua
obj1 = MyAwesomeClass:new()
obj2 = MyAwesomeClass:new()
obj2.attributte2 = "world" -- change the attribute

print(obj1.attribute1) -- 10
print(obj1.attribute2) -- "hello"
print(obj2.attribute2) -- "world"

```

We can create other methods too. Methods are only available to objects of that class.

```lua
function MyAwesomeClass:sum(a, b)
	return a + b + attribute1
end

obj1 = MyAwesomeClass:new()
result = obj1:sum(5, 15)
print(result) -- 30
```

***
There is much more in Lua, but this is what is necessary to know. You can learn more about Lua [Lua](https://www.lua.org/start.html).