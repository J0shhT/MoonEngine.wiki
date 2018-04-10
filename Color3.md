# Data Types > Color3
Color3 is a data type that represents a color of red, green, and blue values. Color3 is the universal data type for color in Moon Engine and is used for anything relating to colors. Color3 RGB component values are normalized and range from 0.0 to 1.0, except when used in the constructor ```Color3.fromRGB``` which allows values to be given from 0 to 255.

# Constructors
## Color3.new
``
Color3 Color3.new()
``

### Description
> Constructs a Color3 whose R, G, and B coordinates are set to (1, 1, 1)

***

``
Color3 Color3.new(number r, number g, number b)
``

### Description
> Constructs a Color3 whose R, G, and B coordinates are set to (r, g, b)

***

## Color3.fromRGB
``
Color3 Color3.fromRGB()
``

### Description
> Constructs a Color3 whose R, G, and B coordinates are set to (1, 1, 1)

***

``
Color3 Color3.fromRGB(int r, int g, int b)
``

### Description
> Constructs a Color3 whose R, G, and B coordinates are set to (r/255, g/255, b/255)

***

# Properties

## R
``
number Color3.R [read-only]
``

### Description
> The red component of the Color3

***

## G
``
number Color3.G [read-only]
``

### Description
> The green component of the Color3

***

## B
``
number Color3.B [read-only]
``

### Description
> The blue component of the Color3

***

# Operators

## Color3 + Color3
``
Color3 (Color3 + Color3)
``

### Description
> Returns a Color3 with each component added by the components of the other Color3

***

## Color3 - Color3
``
Color3 (Color3 - Color3)
``

### Description
> Returns a Color3 with each component subtracted by the components of the other Color3

***

## Color3 * Color3
``
Color3 (Color3 * Color3)
``

### Description
> Returns a Color3 with each component multiplied by the components of the other Color3

***

## Color3 / Color3
``
Color3 (Color3 / Color3)
``

### Description
> Returns a Color3 with each component divided by the components of the other Color3