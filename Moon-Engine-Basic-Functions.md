# Moon Engine API Documentation > Basic functions
These are functions that have been added by Moon Engine that serve as an extension to the Lua basic library. The functions listed below are not in any particular library and are placed inside the global environment. Therefore, refrain from making any variables with the same name as any of these on this page or you will run into problems.

# warn
``
void warn(string message, ...)
``

### Description
> Prints a message to the Moon Engine console output in yellow text. This function works and behaves exactly like ``print``. Calling this function does not stop script execution like ``error`` does.

### Example
```lua
warn("Hello World!") --> "Hello World!" is added to the output in yellow text
```

***

# identity
``
string identity()
``

### Description
> Returns a string of the name of the security context of the current thread. The possible return values are _**GameScript**_, _**CommandLine**_, and _**MoonEngine**_. Security contexts are a backend feature that allows different types of scripts access to different API features.

### Example
```lua
-- When executing in the main game script
print("The current identity is: " .. identity()) --> Prints "The current identity is: GameScript"
```

***

# version
``
string version()
``

### Description
> Returns a string containing the current version of Moon Engine.

### Example
```lua
print(version()) --> Prints "Alpha 1.06"
```