# Moon Engine > Debug Library
This library provides basic debugging features when creating games with Moon Engine. This library serves as a replacement to the original Lua debug library, which has been removed in Moon Engine due to security reasons.

# debug.traceback
``
string debug.traceback()
``

### Description
> Returns a formatted string of the stack trace of the current thread, which is the same as the one printed when an error occurs.

### Example
```lua
print(debug.traceback())
```
```
Stack Begin
Script "TestGame", Line 1
Stack End
```

***

# debug.line
``
int debug.line()
``

### Description
> Returns the line number that this function was called on.

### Example
```lua
print("Current line:", debug.line())
```
```
Current line: 1
```