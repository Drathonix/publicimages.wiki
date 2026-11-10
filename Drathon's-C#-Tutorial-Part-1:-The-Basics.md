This page is something I wrote for a friend. If you found it you're cool

# C# Basics
## Primitives Types

Primitives types are data types which store very simple information. They are the following:

```C#
// integers
byte b = 16000; // A signed 8-bit Integer. Min value at -256 -(2^8) and max at 255 (2^8-1).
// "Signed" refers to the fact that one bit is being used to represent the number's positive/negativeness. Other programming languages support unsigned ints where the integer cannot be negative.
short s = 16000; // A signed 16-bit Integer. Min value around -32000 -(2^16) and max around -32000 (2^16-1).
int i = 64000; // A Signed 32-bit Integer. Has a min value around -2.147 billion -(2^32) and max around 2.147 billion (2^32-1).
long l = 200000000000L; // A Signed 64-bit integer. Has a min value at -(2^64) and max at (2^64). The "L" is usually optional but it does tell the compiler what type the number provided should be considered as.
// decimals
float f = 0.0F; // A signed 32-bit floating point number. The min and max values for this primitive are significantly larger than that of integers but the accuracy of a float gets worse the larger the magnitude (magnitude refers to the size of the number regardless of sign)
double d = 0.0D; // A signed 64-bit floating point. Larger than a float obviously.
// The use of "F" and "D" are usually optional, they simply tell the compiler that the number should be a float or double respectively. Not including "F" or "D" will choose whatever type can support the value. Also I like doing this for clarity sake, I consider it good practice.
// In game dev you really don't need to worry about the inaccuracy of floating point numbers they tend to be sufficiently accurate for our purposes.
// booleans
bool b = true; // A boolean represents only two possible values true and false. These are used in conditional statements.
// chars and strings
char c = 'c'; // Chars represent an int as a text character. Every character has an integer value that represents it.
string s = "string"; // Strings represent an array of characters. They can be used to represent sentences. Since characters are ints you can also use strings to represent a sequence of bytes (where a byte is 8 bits and an int is 4 bytes or 32 bits).
```

C# Supports performing math on nearly all primitives but in some cases more complicated operations may be necessary.
```C#
int i = 1 + 2; // The compiler would just simplify this statement to int i = 3.
int j = i + 4; // obviously this sets j to 7.
j = j * 2; // j = 14
j *= 4; // shorthand for j = j * 4. j = 56
j -= 6; // I think you're smart enough to figure this out.
double k = j * 1.5D; // k = 75.0
k += 0.5; // k = 75.5
int v = (int)k; // (int) casts the double k to an integer. k = 75.5, v = 75, this is a "lossy" operation in that mathmatical precision is lost. Lossy operations require explicit casts.
double l = v; // Since a double is more precise than an int the compiler does not require an explicit cast. v = 75, l = 75.
// Time to challenge you. Without running the program figure out what the int a is equal to.
int a = (int)(((l + v) - (j * i) + 5L) * 1.5F);
Console.WriteLine($"a={a}");
//                ^^^ I'll explain this feature later.
```
```C#
// More String stuff
string s = "l" + "k"; // s = "lk"
s += " hi I'm fat"; // s = "lk hi I'm fat"
char c = s[0] // How you can get the char at a specific location in a string. c = 'l"
c = s[s.Length-1]; // Gets the last char in the string 't'. Note that the Length of a string is not equal to the last index. This is because the first index in a string is 0 rather than 1.
c = s[12]; // Also returns 't' - the Length of the string is 13, the last index is 12.
c = s.Last(); // Also returns the last char. This is a convenience method c adds.
c = s.First(); // Returns the first char.
// Whenever you're writing a program I highly recommend you just type stuff like 'c.' and see what suggestions come up as you may find useful features you may not even know about (I didn't even know about .Last() until writing this tutorial.
```

## Control Flow
"Control Flow" determines what instructions a program executes and in what order. This includes things like conditionals (ifs) and loops.

### If statements
If statements control whether specific instructions will run. Here's some examples.
```C#
int i = 0;
if (i == 0)
{ // "==" checks if the value of in the left operand (i) is equal to the right operand (0). Obviously this is true.
    Console.WriteLine("i=0");
}

if (i < -1)
{ // "<, >, <=, >=" Should be easy to understand. <= stands for "less than or equal to" >= "greater than or equal to"
    Console.WriteLine("i<-1");
}
else
{ // The instructions within an else statement are only called if all other conditions fail.
    Console.WriteLine("i>=-1");
}
int p = 25;
if (i > 0 || p > 50)
{ // "||" is "or". If either operand on the left or right side of an or statement is true the entire statement is true.
    i = 100;
}
else if (i > 10 || p < 10)
{ // Each else-if statement is only checked if all previous conditions are false.
    p = 400;
}
else if (i < 0 && p > 200)
{ // "&&" is "and". An and statement is only true if both operands are true.
    p = 20;
    i = -10;
}
else if ((i <= 10 && p > 30) || (i >= -10 && p < 99))
{
    p = -1;
    i = -2;
}
else
{
    p = 999;
}
// Without running the program, what are p and i's values here?
Console.WriteLine($"p={p},i={i}");
```
One last thing on ifs.
```C#
// This is kind of a strange operator but you would be surprised how useful it is. Consider this statement:
// Randomly generates an int that is either 0 or 1.
int i = new Random().Next(2);
if (i == 0)
{
    i = 1;
}
else
{
    i = 2;
}
Console.WriteLine(i);
// Obviously i will be set to 1. Here's a different way to write that statement.
i = new Random().Next(1);
i = i == 0 ? 1 : 2;
Console.WriteLine(i);
// This is known as the "ternary operator". Effectively it simplies an if-else statement into a 3 part statement.
// The first part i == 0 is the condition.
// The second, between the '?' and the ':' is the true statement.
// The third after the ':' is the false statement.
// I personally love this operator its very useful for simple logic like this but quite unideal in more complicated systems.
```
### Switch Statements
Sometimes you need to account for many possibilities at the same time. In this case using if statements may be completely unideal for humans to write but also for a computer to run. Switch statements allow accounting for many conditions on one switch efficiently. Switch statements can operator on many different data types but I don't use them too often so I'll only provide one example to keep things short. It's important to know that they exist.
```C#
// Int between 0 and 10.
int i = new Random().Next(10);

switch (i)
{
    // if i == 0. One liner. All cases must end with a break statement.
    case 0: Console.WriteLine("hi");
    break;
    
    // if i == 1.
    case 1:
    {
        Console.WriteLine("bonjour");
        break;
    }
    case 5:
    {
        Console.WriteLine("hola");
        break;
    }
    case 8:
    {
        Console.WriteLine("bonjourno");
        break;
    }
    // if none of the cases are met this statement will be ran instead.
    default:
    {
        Console.WriteLine("bye");
        break;
    }
}
```
# Loops
Loops are a way to repeatedly run code. There are a few different types of loops in C# and you should know and understand all of them.
## For Loops
```C#
// This may seem like intimidating syntax but its quite simple
//      VVV - Creates a variable 'i' and sets it to 0 before starting the loop
//             VVV - This condition will be checked before the loop runs its code.
//                     VVV - This condition is called after each iteration of the loop. 
// Basically, this loop runs one time for every integer between 0 and 9 inclusive.
for(int i = 0; i < 10; i++)
{
    Console.WriteLine(i);
}
// This loop runs one time for every integer between 0 and 10 inclusive.
for (int i = 0; i <= 10; i++)
{
    Console.WriteLine(i);
}
// This loop runs one time for every even integer between 0 and 10 inclusive (0 is considered even)
for (int i = 0; i <= 10; i+=2)
{
    Console.WriteLine(i);
}
// This loop runs one time for every odd integer between 1 and 9 inclusive
for (int i = 1; i < 10; i += 2)
{
    Console.WriteLine(i);
}
int k = 5;
// Yes this is actually a thing you can do!
for(;k < 10; k++)
{
    // The loop will still run if no code is inside.
}
// Try to figure out what k is equal to here without running the code.
Console.WriteLine("P1: " + k);

// Ok now for a real test. Try to figure out what 'l' is after this loop finishes
int l = 0;
k = 0;
for(;k < 5; k++)
{
    l = k - l;
}
Console.WriteLine("P2: " + l);
```
## Foreach loops
```C#
// Ok so I will briefly explain what an "IEnumerable" is. An "IEnumerable" is an object which contains enumerable data.
// Data is enumerable if it can be arranged into an ordered structure where each datum is given a unique number to represent it.
// As an example "abcdef" can be enumerated as 1=a,2=b,3=c,4=d,5=e,6=f.
// Many objects in C# including Arrays and Lists are already IEnumerables and anything which implements IEnumerable is easily loopable in a foreach loop.
// For this reason I will briefly introduce arrays here but they will be fully explained later.

Random rand = new Random();
int[] numbers = new int[10];
// Here I am filling the array with 10 random integers between 0-9.
for (int i = 0; i < numbers.Length; i++)
{
    numbers[i] = rand.Next(10);
}

// This is a foreach loop. It will loop through every number sequentially.
int k = 0;
foreach (int n in numbers)
{
    Console.WriteLine($"numbers[{k}]={n}");
    // This is shorthand for k = k+1. Though I should say there is also ++k which on its own is also shorthand for k = k+1.
    // If you're wondering what k++ and ++k do differently here's the explaination.
    // In the statement "int l = ++k" Assuming k = 1. l = 2 and k = 2 after this statement runs.
    // In the statement "int l = k++" Assuming k = 1. l = 1 and k = 2 after this statement runs.
    // Why? ++k increments k first and then accesses the value stored in k. k++ accesses the value stored in k and then increments it.
    // Hence, on its own k++ and ++k are functionally the same but when used in some situations it may be useful.
    // I personally avoid doing this outside of incrementing as I find it extremely confusing and frankly pointless. You likely don't need to know this unless you're doing some significant optimization work.
    k++;
}
// While we're at it let me teach you the "break" statement.
string[] strings = ["hi", "bye", "I HATE YOU", "hello", "whatsup"];
foreach (var item in strings)
{
    if(item == "I HATE YOU")
    {
        Console.WriteLine("You're so mean :(");
        break;
    }
    else
    {
        Console.WriteLine("Nice!");
    }
}
// If you run this program you will see it print two "Nice!" and one "You're so mean :(" and no other nices. Why?
// The "break" statement exits the current loop. This is a very useful thing to remember so DONT FORGET IT.
```
## While Loops
```C#
bool condition = true;
Random random = new Random();
// While loops loop as long as the provided condition is true.
while (condition)
{
    int i = random.Next(10);
    if (i == 5)
    {
        condition = false;
    }
    Console.WriteLine(i + " : " + condition);
}
// This loop prints random numbers between 0-9 until choosing 5.

// Time to teach you the "continue" statement.
int k = 20;
while (k > 0)
{
    // Equivalent as k = k-1. --k is also a thing and yes this is just like k++ and ++k but it does minus one instead.
    k--;
    int i = random.Next(20);
    if (i < 10)
    {
        // Continue is similar to break in that it instantly ends the current iteration of the loop but rather than exitting the loop it continues to the next iteration.
        continue;
    }
    Console.WriteLine(i);
}
//This loop will print choose 20 numbers between 0-19 but it will only print numbers between 10-19.
```
### Do While Loops
```C#
// Do While loops are much rarer to find in a program but they still have uses so I'll show you one.
bool condition = false;
do
{
    Console.WriteLine("How did this run while condition is false???");
} while (condition);
// If you run this program the code within do runs one time even though condition is false, why?
// Well look at the structure of this loop. "do" comes first and "while" comes after.
// Basically in a do while loop first all the code within "do" is executed and then the condition is checked.
// If the condition is true the do code is executed again. 
// Here's a loop that will actually loop at least once.
Random rand = new Random();
condition = true;
do
{
    double d = rand.NextDouble();
    condition = d < 0.5F;
    Console.WriteLine(d + " : " + condition);
} while (condition);
// This loop always runs the code inside once, and if condition is set to false inside the loop it will exit.
```
## A Complicated Example
I made this to demonstrate just how complex control logic can get. If you can understand this you probably can pass an intro to CS course.
```C#
/* This is an example of more advanced control flow behavior with nested loops.
 *  The purpose is to demonstrate that break statements only break the current loop.
 *  It also demonstrates labels and goto statements.
 *  This loop will loop infinitely unless the goto statement runs.
 *  The inner loops prints up to 10 random numbers between 0-99 unless that number < 20.
 *  If the number if 90 the goto statement is called and the loops exit.
 *  If the number is between 30 and 40 inclusive the number is not printed because the loop continues.
 */
Random rand = new Random();
l1:  while (true)
{
    Console.WriteLine("AGAIN");
    for (int i = 0; i < 10; i++)
    {
        int k = rand.Next(100);
        if (k >= 30 && k <= 40)
        {
            continue;
        }
        Console.WriteLine(k);
        if (k == 90)
        {
            // Exits the while loop.
            // Goto statements go to a specific line of code. Functionally, every loop ends with a hidden goto statement which restarts the loop code. Isn't that interesting?
            goto l2;
            // If labelled breaks were allowed this would exit the while loop.
            // Currently this is a preview feature for the C# language but other languages may support it.
            //break l1;
        }
        if (k < 20)
        {
            // Breaks this for loop.
            break;
        }
    }
}
l2:
{
    Console.WriteLine("Goto called loop broken.");
}
```

# Conclusion
[You're done with part 1 move on to part 2 now](https://github.com/Drathonix/publicimages/wiki/Drathon's-C%23-Tutorial-Part-2:-Functions,-Classes,-Fields,-and-Methods)