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

# Function

# Class