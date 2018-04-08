# Moon Engine > Time Library
This library provides basic time information functions and counters for measuring time inside your game. Some functions in here can be used as replacements of the time functions inside the ``os`` library of Lua, which is removed in Moon Engine.

# time.epoch
``
int time.epoch()
``

### Description
> Returns the number of seconds elapsed since the Unix Epoch (January 1st, 1970). This number does not include millisecond accuracy and returns a whole number only. Use ``time.elapsed()`` if you need accurate millisecond time calculations.

### Example
```lua
print(time.epoch())
```
```
1523164752
```

***

# time.elapsed
``
number time.elapsed()
``

### Description
> Returns the number of seconds elapsed since the program started, with millisecond accuracy included.

### Example
```lua
print(time.elapsed())
```
```
0.24699999392033
```

***

# time.frameDelta
``
number time.frameDelta()
``

### Description
> Returns how long it took to render the last frame in seconds.

### Example
```lua
print(time.frameDelta())
```
```
0.006936
```

***

# time.startTimer
``
void time.startTimer(string label)
``

### Description
> Starts a stopwatch-like timer with the specified label. Use ``time.stopTimer()`` with the same label to end the timer and get the elapsed time between the start and end.

### Example
```lua
time.startTimer("test")
--some code here
local elapsed = time.stopTimer("test")
print(elapsed)
```
```
0.002618
```

***

# time.stopTimer
``
number time.stopTimer(string label)
``

### Description
> Stops the timer started with ``time.startTimer()`` that had the specified label. This function returns, in seconds, how long was elapsed since the timer was started (with millisecond accuracy).

### Example
```lua
time.startTimer("test")
--some code here
local elapsed = time.stopTimer("test")
print(elapsed)
```
```
0.002618
```