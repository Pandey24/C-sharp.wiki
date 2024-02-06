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
### SOLID Principle:
* S: Single Responsibility Principle (SRP): one class has only one reason to change.
* O: Open/Close Principle (OCP): class open for extension but closed for modification.  
* L: Liskov Substitution Principle (LRP): The base class object should be replaced by the derived class.
* I: Interface Segregation  Principle (SRP): The interface should not have an unnecessary method to implement.
* D: Dependency inversion Principle (SRP): Loosely coupled code. do not pass concrete class objects.
[solid principle details](https://github.com/Pandey24/DesignPattern/wiki/SOLID-Principle)
