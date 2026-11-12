# Scopes
Before we talk about object oriented programming (OOP) principles we have to talk about [scopes](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/scope). Take a look at this code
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
A [Function](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/building-software/local-functions) is an object which can be Invoked with 0 or more arguments to perform tasks and possibly return a value. Functions exist outside of all classes.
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
Ok so this is extremely important. Lock in. [Classes](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/classes) provide us ways to reuse code in other files. Lets start by looking at an example a class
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
# Properties
I think [properties](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/properties) are a little more complicated syntax wise hence why I've separated them. Take a look this class-fragment
```C#
class Apple
{
    // ...
    // What if we wanted to prohibit the Size field from being modified incorrectly?
    // Well first of all changing the access modifier from public to private prevents the field from being accessed outside the class
    private int Size = 1;

    // This is what's known as a "setter" the purpose of a setter is to provide a way for a value to be modified while controlling the changes being made.
    // In this case the size value is clamped to a number between 0 and 10 preventing the size from being changed to a number outside this range.
    public void SetSize(int size)
    {
        Size = Math.Clamp(size,0,10);
    }
    // This is what's known as a "getter"
    // The purpose of a getter is to return the field's current value however you may find it necessary to change the returned value.
    public int GetSize()
    {
        return Size;
    }
    // ...
}
```
Now, setters and getters became extremely common-place in the computer science world so some modern languages saw it necessary to implement a simple way to create them. In C# a field with a getter method and optionally a setter method is known as a "Property". In source code accessing a property is no different from accessing a field, but internally every time a property value is gotten it calls the property's getter method and every time its value is set its setter method is called. Here's a few examples of a property using the Apple class' Size field.
```C#
class Apple
{
    // In this case the size field has a getter method declared but no setter method. Since this is an empty getter method there is no functional difference between this and a field.
    //                         VVV - This sets the property's initital value.
    public int Size { get; } = 1;
}

class Apple
{
    // In this case the size field has a getter and setter declared. Once again this is still not functionally different from a field.
    public int Size { get; set; } = 1;
}

class Apple
{
    // This property declares a getter which adds 10 to the value of the property and a setter which clamps the size between 0 and 10.
    //                    VVV "=>" this is lambda syntax I will explain lamda expressions later as they're awesome.                                   
    //                        VVV "field" is a keyword which returns the reference to the property's internal field, its functionally the same as referencing the Size field (when it is a field not a property).
    //                                                         VVV "value" is a keyword which references the value being passed into the setter method. Basically when the line "Size = 10;" executes 10 is the value.
    public int Size { get => field + 10; set => field = int.Clamp(value, 0, 10); } = 1;
}

class Apple
{
    // This property is functionally the same as the previous one, I'm doing this to show that there are many ways you can write these.
    public int Size
    {
        get
        {
            return field + 10;
        }
        set
        {
            field = int.Clamp(value, 0, 10);
        }
    } = 1;
}

class Apple
{
    // This is the "required" keyword. It indicates that this property must be set when a new instance of Apple is created.
    //                                     VVV As you can see, there is no default value at the end of this property.
    public required int Size { get; set; }
}

class Apple
{
    /* Here's a weird one. This is a property with a "backing field".
     * This may seem redundant since properties usually have their own field and in many cases it might be but it is useful in some cases.
     * Properties with backing fields do not internally create their own field, they instead use the backing field referrence.
     * This allows code outside of the Apple class to access the property, forcing them to use the setter and getter methods.
     * Meanwhile code within the Apple class can modify the backing field directly, allowing for greater control.
     * Hopefully you understand this concept but don't worry too much about using it I imagine its only useful for some very specific cases. Its good to have in the back of your mind.
    */

    // It's standard to start private members with "_". Following standard is good but even I forget to do this all the time so don't sweat it.

    private int _size = 1;
    public int Size { get => _size + 10; set => _size = int.Clamp(value, 0, 10); }

    // Anyways this method bypasses the Size property allowing us to set the size to eleven.
    public void SetSizeTo(int _size)
    {
        // I haven't used the "this" keyword yet because it hasn't been necessary to. "this" simply is a reference to the instance a method is called on.
        // Static methods cannot reference this.
        // Why was it necessary here, well in this case I purposefully included a parameter named "_size" which hides the field "_size". Therefore to reference the field I had to reference the instance which has the field using "this."
        this._size = _size;
    }
    // This method bypasses the property's getter allowing us to get the actual size rather than the size+10.
    public int GetActualSize()
    {
        return _size;
    }
}
```
# Passing by Value Vs Passing by Reference
I think it's important to understand this now. What do I mean by "value" and reference"? Starting with value a value is a state within the computer, when a value is changed the original value is lost. A reference is a location which points to a value, when a reference's value is changed the reference remains the same, but if a reference is changed to another reference the original reference is lost. This probably still confuse you so lets look at some actual code.
## Values
```C#
void EatApple(Apple apple, int times){...}
```
In this method two values are being accepted: the first value is actually a REFERENCE to an instance of an Apple, the second value just some number. I bet I confused you there right? Well consider how you would subtract "times" from the Apple's size value. It would look like this
```C#
void EatApple(Apple apple, int times){
    apple.Size-=times;
}
```
If "apple" is not a reference why does changing its Size value not change the value of "apple". Well this is because "apple.Size" References the apple instance's Size field and changes the value of that reference. So what happens if we do this:
```C#
static void EatApple(Apple apple, int times){
    apple.Size-=times;
    times=-times;
    apple = new Apple(){
       Size = apple.Size-10,
       Color = apple.Color
    };
}
static void Example(){
    Apple apple = Apple.RandomApple();
    Console.WriteLine(apple.Size);
    int timesToEat = 5;
    Console.WriteLine(timesToEat);
    EatApple(apple,timesToEat);
    Console.WriteLine(apple.Size);
    Console.WriteLine(timesToEat);
}
```
If you run the Example() method (while its inside the Apple class) you will see that after the EatApple method is called "apple"'s size value will be changed but "timesToEat" will remain unchanged. This is because (possibly repeating myself) when you pass "apple" and "timesToEat" into EatApple what you are actually doing is passing a reference to an Apple instance as a value and passing a int value. Changing the value of times within the method has no effect on the value passed into the method. Likewise changing the value of "apple" inside the EatApple method have no effect on the value being passes into the method.
## References
Now references might be more difficult to understand. Just know you're not really forced to use these but it is nice that C# allows for such behavior. We can pass references into methods instead of values explicitly, here's how:
```C#
//                   VVV The ref keyword indicates that you're passing in a reference.
static void EatApple(ref Apple apple, ref int times)
{
    // Even though "apple" is a reference of an Apple instance this line is functionally no different from when a value is passed in.
    apple.Size -= times;
    // This line sets the value of the REFERENCE stored in "times" to -negative the current value stored in the times reference.
    times = -times;
    // This line sets the value of the REFERENCE stored in "apple" to a new apple instance with the same color but a with a size -10.
    apple = new Apple()
    {
        Size = apple.Size - 10,
        Color = apple.Color
    };
}
static void Example()
{
    Apple apple = Apple.RandomApple();
    Console.WriteLine(apple.Size);
    int timesToEat = 5;
    Console.WriteLine(timesToEat);
    //       VVV Anytime a method requires a ref you must use the ref keyword on any non ref variables you pass in.
    EatApple(ref apple, ref timesToEat);
    // You can see that the changes made to apple and timesToEat inside the EatApple method persisted outside the method.
    Console.WriteLine(apple.Size);
    Console.WriteLine(timesToEat);
}
```
# Useful Resources
https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/properties
