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
Hopefully this should be enough for you to understand what functions are.
# Classes, Fields, and Methods
Ok so this is extremely important. Lock in. Classes provide us ways to reuse code in other files. Lets start by looking at an example a class
```C#
// Classes always have a name.
class Apple
{
    // Everything declared in a class falls under the umbrella term "Member".

    // This Member is a "Field". Fields store data.
    // VVV "public", "protected", "private", and "internal" are known as "access modifiers" These modifiers determine what program scopes can access the Class Member. "public" allows the member to be accessed anywhere.
    //     VVV The field's type.
    //            VVV The field's Name.
    //                     VVV The default value of the field. This is optional in some cases but here I'm declaring it.
    public string Color = "green";
    // Before we move on there's something important to mention immediately. This field does not have the "static" keyword meaning its an instance field.
    // Anytime the Apple class is Instantiated its instance will have the Color field as well as any other non-static fields, properties, and methods declared as class members.

    // Another field which stores an int.
    public int Size = 1;

    // Looks like a function right? Well yes but this function is known as a "Method"
    // Any functions declared within a class are methods.
    // This method is an instance method like Color and Size are instance fields since it lacks the "static" access modifier.
    public void ChangeColor(string newColor)
    {
        // This modifies the Color field directly.
        Color = newColor;
    }
    // Another instance method. This one reduces the apple's size if it has not already been fully eaten and returns true if the apple was successfully consumed.
    public bool Eat()
    {
        if(Size <= 0)
        {
            return false;
        }
        Size--;
        return true;
    }

    //      VVV The static access modifier indicates that this Field is not an instance member meaning that there only exists one rand Field in the Apple class and every instance of Apple accesses the same value.
    //                            VVV By now you're used to seeing "new Random()" - this is shortenable to new() only if the compiler knows what the new object instance is supposed to be.
    // VVV This field is private which means it can only be accessed within this class.
    private static Random rand = new();
    // This is a static method which can be called using "Apple.RandomApple()"
    public static Apple RandomApple()
    {
        // This is a different way to write a switch statement.
        string color = rand.Next(5) switch
        {
            0 => "red",
            1 => "orange",
            2 => "yellow",
            3 => "green",
            // (default)
            _ => "white",
        };
        // Ok so what's up with "new" anyways. The new statement is used to create new object instances. Each time new is called it creates space in memory for that object and calls the relevant constructor. The apple class does not have any declared constructors so the compiler creates a "default constructor" with no parameters.
        return new Apple()
        // This allows overriding the default initial values for the apple that was just created.
        {
            Color = color,
            // Here size is a number between 3 and 5 inclusive.
            Size = 3+rand.Next(3)
        };
    }
    //            VVV "readonly" is an access modifier that prevents changing the initial value of this field. Why ever use this? typically devs do so to prevent unnecessary modification but it also can improve the programs runtime by preventing unnecessary checks.
    public static readonly Apple MyFavorite = new()
    {
        Color = "red",
        Size = 6
    };

}
```
Now you try. Create a file "Apple.cs" and paste the code in there. In your main program, mess around with creating apples yourself and using the static random apple. Maybe even eat my favorite apple actually don't do this or I'll kill you and EVERYONE YOU LOVE YOU HAVE BEEN WARNED.