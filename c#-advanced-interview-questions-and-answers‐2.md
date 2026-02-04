### Difference between
* **Overrite & new **
* **method Overrite & method hiding **
* override: overrides the functionality of a virtual method in a base class, providing different functionality(virtual keyword is mandatory).
```c#
class BaseClass
{
    public virtual void Display()
    {
        Console.WriteLine("Base Class Display");
    }
}

class DerivedClass : BaseClass
{
    public override void Display()
    {
        Console.WriteLine("Derived Class Display");
    }
}

```
* new: hides the original method (which doesn't have to be virtual (virtual is not mandatory), providing different functionality. This should only be used where it is absolutely necessary.
```c#
class BaseClass
{
    public void Display()
    {
        Console.WriteLine("Base Class Display");
    }
}

class DerivedClass : BaseClass
{
    public new void Display()
    {
        Console.WriteLine("Derived Class Display");
    }
}

```
<html>
<body>

Feature | ref | out | in
-- | -- | -- | --
Initialization required | ✔ Yes | ❌ No | ✔ Yes
Method must assign | ❌ No | ✔ Yes | ❌ No
Can modify value | ✔ Yes | ✔ Yes | ❌ No
Direction | In/Out | Out only | In only
Typical use | Update value | Return data | Performance

</body>
</html>

```c#

void Print(in int x)
{
    // x = 10; ❌ compile-time error
    Console.WriteLine(x);
}

int a = 20;
Print(in a);


//
void GetData(out int x)
{
    x = 100;
}

int a;
GetData(out a);
Console.WriteLine(a); // 100


//
void Update(ref int x)
{
    x = x + 10;
}

int a = 5;
Update(ref a);
Console.WriteLine(a); // 15


```
### SOLID Principle:
* S: Single Responsibility Principle (SRP): one class has only one reason to change.
* O: Open/Close Principle (OCP): class open for extension but closed for modification.  
* L: Liskov Substitution Principle (LRP): The base class object should be replaced by the derived class.
* I: Interface Segregation  Principle (SRP): The interface should not have an unnecessary method to implement.
* D: Dependency inversion Principle (SRP): Loosely coupled code. do not pass concrete class objects.
[solid principle details](https://github.com/Pandey24/DesignPattern/wiki/SOLID-Principle)
