# Moon Engine > Time Library
This library provides basic debugging features when creating games with Moon Engine. This library serves as a replacement to the original Lua debug library, which has been removed in Moon Engine due to security reasons.

# time.epoch
``
int time.epoch()
``

### Description
> Returns the number of seconds elapsed since the Unix Epoch (January 1st, 1970).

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
int time.elapsed()
``

### Description
> Returns the number of seconds elapsed since the program started.

### Example
```lua
print(time.elapsed())
```
```
4.61
```

***

# time.frameDelta
``
int time.frameDelta()
``

### Description
> Returns the number of seconds elapsed since the last frame was rendered.

### Example
```lua
print(time.frameDelta())
```
```
0.006936
```