# Scopes
Before we talk about object oriented programming (OOP) principles we have to talk about scopes. Take a look at this code
```C#
{
 {
   int j = 0;
   Console.WriteLine(j);
 }
 Console.WriteLine(j);
}
Console.WriteLine(j);
```
This code is not valid because of how scopes work. Basically in C# any time curly braces are used "{}" the code within those braces is considered to be a part of a separate scope. Variables (like 'j') declared within an inner scope cannot be accessed by outer scopes but variables declared in an outer scope can be accessed by inner scopes. Here's a valid version of the code above.
```C#
int j = 0;
{
 {
   Console.WriteLine(j);
 }
 Console.WriteLine(j);
}
Console.WriteLine(j);
```
Since 'j' is now declared in the outermost scope all inner scopes can access it. C# also enforces some additional rules you should be aware of.
1. Variables declared in an outer scope cannot be redeclared in an inner scope even if that scope reference comes before the outer scopes:
```C#
// Yes, even the body of an if statement is an inner scope. This also applies to loops and switches.
if(true){
   // The compiler will complain about this.
   int i = 0;
}
int i = 0;
```
If I notice more rules I'll list them here.

Anyways, understanding scopes is important for how OOP works. So now that that's done lets get into it.

# Functions
A Function is an object which can be Invoked with 0 or more arguments to perform tasks and possibly return a value. Functions exist outside of all classes.
Here's some examples
```C#
// VVV This indicates the function returns an integer.
//     VVV This is the function name.
//         VVVVVVVVVVVV This is the function's parameters. Each parameter follows the format "type" "name". When a method is called all of its parameters must be assigned a value.
int Add(int x, int y)
{
    // This is the function body
    // The return keyword immediately exits the function and provides whatever result to the exit point.
    return x + y;
}
Console.WriteLine("1+2=" + Add(1, 2));
// In this case the return type is "void". Void functions do not return any value.
void WriteLine(string str)
{
    if (str == "mean")
    {
        // return can still be used in void functions to exit the function at any point.
        return;
    }
    Console.WriteLine(str);

}
WriteLine("mean");
WriteLine("This is useless???");
// In this case the function has no arguments BUT it accesses a value from the outer scope.
int l = 1234;
void PrintL()
{
    Console.WriteLine($"l={l}");
}
PrintL();
```