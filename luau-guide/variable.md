# Variables

A variable is a named place to store a value so you can use it later. Declare most variables with `local`:

```luau
local greeting = "Hello!"
print(greeting)
```

Here, `greeting` is the variable name and `"Hello!"` is its value. Luau figures out the value's type from what you assign to it.

## Changing a variable

Variables declared with `local` can be reassigned. Use `=` to give a variable a new value:

```luau
local score = 0
score = score + 10
print(score) -- 10
```

The `=` operator assigns a value. To compare two values, use `==`.

You can declare a variable before you know its value:

```luau
local selectedItem
selectedItem = "Key"
```

An unassigned variable has the value `nil`.

## Storing different kinds of values

Variables can store any Luau value, including numbers, strings, booleans, tables, functions, and Roblox datatypes.

```luau
local lives = 3
local playerName = "John"
local isPlaying = true

local player = {
    name = playerName,
    lives = lives,
}

local position = Vector3.new(0, 5, 0)
```

See [Datatypes](datatypes.md) for more kinds of values.

## Local scope

A local variable is only available in the block where it is declared and in blocks nested inside it. Blocks are created by constructs such as functions, `if` statements, and loops.

```luau
local message = "Outside the if"

if true then
    local detail = "Inside the if"
    print(message) -- The outer local is available here.
    print(detail)
end

-- detail is not available here.
```

Prefer `local` variables. They make it clear where a value is used and help avoid accidentally changing shared state. Avoid creating globals by assigning to a name without first declaring it as `local`.

## Type annotations

Luau can infer a variable's type from its initial value. You can also add a type annotation to make the intended type explicit:

```luau
local score: number = 0
local playerName: string = "John"
local isPlaying: boolean = true
```

Annotations can help catch mistakes while writing code, but they do not change the value at runtime.

## Naming variables

Choose names that explain what a value represents. Variable names can contain letters, numbers, and underscores, but cannot start with a number. Luau treats uppercase and lowercase letters as different, so `score` and `Score` are different names.

```luau
local roundNumber = 1
local maximumHealth = 100
```

## Multiple assignment

Luau lets you assign several variables in one statement:

```luau
local x, y = 10, 20
x, y = y, x -- Swap their values.
```

[Next page: Logging](logging.md)
