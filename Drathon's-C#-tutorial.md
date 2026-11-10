This page is something I wrote for a friend. If you found it you're cool

# C# Basics
### Primitives Types

Primitives types are data types which store very simple information. They are the following:

```C#
// integers
int i = 0; // A Signed 32-bit Integer. Has a min value around -2.147 billion (-(2^32)) and max around 2.147 billion (2^32-1).
// "Signed" refers to the fact that one bit is being used to represent the number's positive/negativeness. Other programming languages support unsigned ints where the integer cannot be negative.
long l = 0L; // A Signed 64-bit integer. Has a min value at -(2^64) and max at (2^64)
// decimals
float f = 0.0F; // A signed 32-bit floating point number. The min and max values for this primitive are significantly larger than that of integers but the accuracy of a float gets worse the larger the magnitude (magnitude refers to the size of the number regardless of sign)
double d = 0.0D; // A signed 64-bit floating point. Larger than a float obviously.
// In game dev you really don't need to worry about the inaccuracy of floating point numbers they tend to be sufficiently accurate for our purposes.
// booleans
bool b = true; // A boolean represents only two possible values true and false.
// chars and strings
```
