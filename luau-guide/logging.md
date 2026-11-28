# Logging

Logging means writing messages from your script so you can see what it is doing. In Roblox Studio, these messages appear in the **Output** window. Logging is useful for checking values, following a script's progress, and diagnosing problems.

## `print()`

Use `print()` to write an informational message:

```luau
print("The round has started")
```

You can pass multiple values to `print()`. This is often clearer than joining values into one string:

```luau
local playerName = "Alex"
local score = 25

print("Player:", playerName, "Score:", score)
```

## `warn()`

Use `warn()` for a message that may need attention, but does not need to stop the script:

```luau
local coins = 0

if coins == 0 then
    warn("The player has no coins")
end
```

Warnings are highlighted in the Output window, making them easier to spot among regular messages.

## `error()`

Use `error()` when the script cannot continue because something has gone wrong. It reports an error and stops the current thread:

```luau
local item = nil

if item == nil then
    error("Expected an item, but none was provided")
end
```

Don't use `error()` just to report an ordinary condition; use `print()` or `warn()` when execution can continue.

## Logging values while debugging

Print values near the code you are investigating to check what the script received or calculated:

```luau
local damage = 15
local health = 100

print("Damage:", damage, "Health before:", health)
health = health - damage
print("Health after:", health)
```

Remove temporary, noisy debug messages when you no longer need them. Keep useful messages specific so you can tell what they refer to.

[Next page: Datatypes](datatypes.md)
