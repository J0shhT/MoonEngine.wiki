# Data Types > Vector2
Vector2 is a data type that represents a 2D coordinate of X and Y. Vector2 is used often in representing 2D positions or velocity in Moon Engine. The Vector2 data structure also has properties for further information of a vector such as magnitude and area.

# Constructors
## Vector2.new
``
Vector2 Vector2.new()
``

### Description
> Constructs a Vector2 whose X and Y coordinates are set to (0, 0)

***

``
Vector2 Vector2.new(number x, number y)
``

### Description
> Constructs a Vector2 whose X and Y coordinates are set to (x, y)

***

# Properties

## X
``
number Vector2.X [read-only]
``

### Description
> The X coordinate of the Vector2

***

## Y
``
number Vector2.Y [read-only]
``

### Description
> The Y coordinate of the Vector2

***

## Magnitude
``
number Vector2.Magnitude [read-only]
``

### Description
> The length of the Vector2

***

## Area
``
number Vector2.Area [read-only]
``

### Description
> The total area of the Vector2

***

## Angle
``
number Vector2.Angle [read-only]
``

### Description
> The angle (in radians) formed from the hypotenuse of the Vector2

***

# Operators

## Vector2 + Vector2
``
Vector2 (Vector2 + Vector2)
``

### Description
> Returns a Vector2 translated by Vector2

***

## Vector2 - Vector2
``
Vector2 (Vector2 - Vector2)
``

### Description
> Returns a Vector2 translated by -Vector2

***

## Vector2 * Vector2
``
Vector2 (Vector2 * Vector2)
``

### Description
> Returns a Vector2 with each component multiplied by the components of the other Vector2

***

## Vector2 / Vector2
``
Vector2 (Vector2 / Vector2)
``

### Description
> Returns a Vector2 with each component divided by the components of the other Vector2