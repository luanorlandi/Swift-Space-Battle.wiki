In this page you will quickly learn some basic concepts in Lua and programming in general.

You may skip if you like to or already have some knowledge in this field, but if you know nothing about programming, it's recommended to read this page.

Keep in mind that I'm not professional teacher or writer. You may learn better through other sources like the online book [Programming in Lua](https://www.lua.org/pil/contents.html)

# Variable

To store data in memory we use variables. A Variable can contain anything: number, string (text), image... See the example below:

````lua
myVariable = 1 -- assign a value to the variable

print(myVariable + 1) -- show to user the result of 1+1
```

Note the text in gray, the use of -- indicate a comment. Comments are ignored when the program run.

If we change the value in the variable, the value stored before will be lost from the variable. The word lost might be the best word at this level of abstraction.

A variable can store only type of value and a single one (one number or one string), unless it's a table.

## Table

A table is a structure to hold more than value and more than type of value. See this example:

```lua
myTable = {}
myTable[1] = 10
myTable[2] = 3.14
myTable[3] = "hello"
table.insert(myTable, "value inserted")
```