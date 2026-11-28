# Datatypes

Datatypes (also called types) describe what kind of value a piece of data is. The type determines what the value represents and which operations make sense for it.

Luau has a small set of basic types. Roblox also provides many useful datatypes for positions, colors, objects, and other game data.

## Numbers

Numbers represent whole numbers and decimals. Luau uses the `number` type for both; there is no separate integer type.

```luau
local lives = 3
local speed = 16.5

print(lives + 1)
print(speed * 2)
```

You can use arithmetic operators such as `+`, `-`, `*`, `/`, and `%` with numbers.

## Strings

A string is text. Put it inside matching single or double quotation marks.

```luau
local greeting = "Hello, world!"
local playerName = 'Alex'

print(greeting .. " Welcome, " .. playerName)
```

Use `..` to join strings together. A string containing a number is still a string, so convert values when you need to do arithmetic.

## Booleans

A boolean has one of two values: `true` or `false`. Booleans are often used for settings and conditions.

```luau
local isReady = true

if isReady then
    print("Ready to start")
end
```

## `nil`

`nil` means that a value is absent or has not been set. It is different from `false`, `0`, and an empty string (`""`).

```luau
local selectedItem = nil

if selectedItem == nil then
    print("Nothing is selected")
end
```

Assigning `nil` to a table field removes that field:

```luau
local settings = {music = true}
settings.music = nil
```

## Tables

Tables are Luau's general-purpose collections. They can be used as arrays (ordered lists), dictionaries (key-value collections), or a mix of both.

```luau
local fruits = {"apple", "banana", "orange"}
print(fruits[1]) -- Arrays start at 1 in Luau.

local player = {
    name = "Alex",
    score = 10,
}
print(player.name)
print(player["score"])
```

Use `#` to get the length of a list with no gaps:

```luau
print(#fruits) -- 3
```

Tables can contain other tables, as well as values of different types. They are the main way to group related data in Luau.

## Functions

Functions are values that hold reusable instructions. They can accept values (arguments) and return results.

```luau
local function add(a, b)
    return a + b
end

local total = add(2, 3)
print(total) -- 5
```

Functions can also be stored in variables or tables and passed to other functions.

## Threads

A thread represents a running or suspended Luau task, such as a coroutine. Threads are less common in everyday scripts than the types above.

```luau
local taskThread = coroutine.create(function()
    print("Running in a coroutine")
end)

coroutine.resume(taskThread)
```

## Roblox datatypes

Roblox engine APIs provide additional datatypes. These are commonly used to describe objects and values in a Roblox experience.

### `Instance`

An `Instance` is an object in the Roblox data model, such as a `Part`, `Folder`, or `Script`.

```luau
local part = Instance.new("Part")
part.Name = "MyPart"
part.Parent = workspace
```

### `Vector2` and `Vector3`

Vectors store two or three numeric components. `Vector2` is often used for 2D coordinates, while `Vector3` is commonly used for 3D positions, directions, and sizes.

```luau
local screenPoint = Vector2.new(100, 50)
local position = Vector3.new(0, 5, 0)
```

### `CFrame`

A `CFrame` stores a 3D position and orientation. It is frequently used for positioning and rotating parts.

```luau
local part = workspace.Part
part.CFrame = CFrame.new(0, 5, 0)
```

### 3D Datatypes

The 3D datatypes, `Vector3` and `CFrame` _cannot_ be mistaken with eachother.

```luau
local myCFrame = CFrame.new(0,5,0)
local myVector = Vector3.new(0,-5,0)
myCFrame += myVector --This will cause an error.
```

### `Color3` and `BrickColor`

`Color3` represents a color using red, green, and blue components. `BrickColor` is a named color type used by some Roblox properties.

```luau
local brightRed = Color3.fromRGB(255, 0, 0)
local namedRed = BrickColor.new("Bright red")
```

### `UDim` and `UDim2`

These datatypes are used for GUI dimensions. A `UDim` combines a scale and an offset; `UDim2` combines one for each axis.

```luau
local size = UDim2.new(0.5, 0, 0, 40)
```

### `EnumItem`

An enum item is one named option from a Roblox enumeration. For example, `Enum.Material.Grass` is a material choice.

```luau
local material = Enum.Material.Grass
workspace.Part.Material = material
```

### Other useful Roblox datatypes

- `NumberRange` stores a minimum and maximum number.
- `NumberSequence` stores values that change along a range, often used for particle properties.
- `ColorSequence` stores colors that change along a range.
- `Ray` represents a 3D ray with an origin and direction.
- `DateTime` represents a date and time.

## Checking a value's type

Use `type()` for Luau's basic types. In Roblox, use `typeof()` when you need to identify an engine datatype such as `Vector3` or `Instance`.

```luau
print(type("hello")) -- string
print(type(12)) -- number
print(typeof(Vector3.new(1, 2, 3))) -- Vector3
print(typeof(workspace)) -- Instance
```

Understanding a value's type helps you choose the right operations and avoid mixing up values, such as adding text to a number.

[Next page: Variables](variable.md)
