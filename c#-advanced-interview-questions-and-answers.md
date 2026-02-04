 ### c# advanced interview questions and answers
reference link [c# advanced interview questions and answers](https://www.youtube.com/watch?v=rtOcOJoMaAY&t=37s)
## Type of memory | value type reference type
Memory Type:
In C#, data types are generally categorized into two main groups: value types and reference types. 

**Value Types:**
Stored in Stack: Value types are typically stored on the stack. The stack is a region of memory that is used for local variables and is managed automatically by the runtime.
Directly Contain Data: Value types directly contain their data, and when you assign a value type to another variable or pass it as a method parameter, a copy of the value is created.
Examples of value types include primitive types like int, float, char, and user-defined structs.

**Reference Types:**
Stored in Heap: Reference types are stored on the heap. The heap is a region of memory that is managed explicitly by the developer or, in the case of managed languages like C#, by the garbage collector.
Contain a Reference: Reference types do not contain the actual data but instead contain a reference to the memory location where the data is stored.
Examples of reference types include classes, arrays, interfaces, and other non-primitive types.

## Garbage collection
Garbage collection is an automatic memory management feature in programming languages like C# that helps developers manage memory efficiently by automatically reclaiming memory that is no longer in use. The primary goal of garbage collection is to free up memory occupied by objects that are no longer reachable or referenced by the program, preventing memory leaks and improving overall system performance.

### How Garbage Collection Works in C#:
Mark and Sweep Algorithm:
C# primarily uses a garbage collection algorithm based on the "mark and sweep" approach.
The garbage collector identifies and marks objects that are still reachable and actively in use.
It then sweeps through the heap, reclaiming memory occupied by objects that are not marked (unreachable).

### Types of Garbage or Generational Garbage Collection::
C# uses a generational garbage collection approach, dividing objects into three generations: 0, 1, and 2.
**Short-lived Objects (Generation 0):**
Objects that are quickly created and become unreachable shortly afterward.Newly created objects start in Generation 0. 
These are collected frequently in Generation 0 garbage collections.

**Medium-lived Objects (Generation 1):**
Objects that survived one or more garbage collection cycles.

**These are promoted to Generation 1.Long-lived Objects (Generation 2):**
Objects that have survived multiple garbage collection cycles. These are promoted to Generation 2. basically only global variables are available here.

### IDisposable vs Finalizer (Destructor)
IDisposable (Dispose() method)
What it is

Used to manually release unmanaged resources

Called explicitly by developer

Deterministic cleanup ✅
```c#
public class FileLogger : IDisposable
{
    private FileStream _stream;

    public FileLogger()
    {
        _stream = new FileStream("log.txt", FileMode.Create);
    }

    public void Dispose()
    {
        _stream.Dispose();
    }
}

using (var logger = new FileLogger())
{
    // work
} // Dispose called automatically here

```
### Finalizer (~ClassName())

What it is

Called by Garbage Collector

Non-deterministic ❌

Used as a safety net only
```c#
Example
public class FileLogger
{
    ~FileLogger()
    {
        // cleanup unmanaged resources
    }
}

```
📌 Key points

You don’t control when it runs

Slower (extra GC cycle)

Should NOT be relied on
## Serialization DeSerialization:
Serialization is the process of translating a data structure or object state into a format (json) that can be stored or transmitted
![serialization](https://github.com/Pandey24/C-sharp/assets/66694689/78347685-5a0f-4a31-a5de-ed5750d5fa72)


## Delegate:

Delegates in C# serve as a powerful mechanism for implementing callback functions, event handling, and Decoupling of the method. 
a delegate is a type that represents reference to methods with a particular parameter list and reference type.
Type of delegate:
### 1.Single delegate :
it can be used to invoke a single method. it store at a time single method.when assigne other method then it overright.
Example :
```C#
public int add(int num1,int num2)
{
return num1+num1;
}
public int sub(int num1,int num2)
{
return num1+num1;
}
//declear a delegate
public delegate int PerformCalulation(int x,int y);
//how to use
PerformCalulation calculate=add;
calculate(5,10); // this will return 15
PerformCalulation calculate=sub;
calculate(5,10); // this will return 5
```
### 2. Multicast delegate
it is an extension of normal delegates. It can store more then one method at a time.
it use + or += or - or -= operator use.
it is based on FIFO.

```c#
PerformCalulation calculate=null;
calculate+=add;
calculate+=subtract;
calculate(5,10); // this will return 15 and 05
```
### 3.Generic delegate:
1. Func
it store which have zero to 16 parameters. Method must have a single output.It's last parameter is return type.
```c#
//declear a generic delegate
Func<double> singleParam=getpi; //public double getpi() { return 2.5;}
Func<int,int,int> multiParam=add; // first int is out and remaining is output
//call 
singleParam();
multiParam(5,10);// this will return 15 and 05
```
2.Action
an action delegate is used to hold a method that has a void return type.
```c#
//declare a generic delegate
Action  actiondele= printText; // public void printText() {return "single";}
Action<string>  actiondele2= printText; // public void printText( string print) {return print;}
//call
 actiondele();
 actiondele2("print me");
```
3 predicate
it takes only one input and only boolean return type
```c#
Predicate<int> predicate=Isnumber;//public bool Isnumber(int num) { return true;}
 predicate(5);
````

###Extension methods

 Enable you to add methods to existing functions without derivation or modification.these are always static but used as normal methods. we pass existing classes using this keyword.

```c#
//Extends: How to extend features in an existing class without breaking any change in an existing class
using System;

namespace HelloWorld
{
public  static class StringHelper
{
public static string ToTitleCase(this string Name)
{
return System.Globalization.CultureInfo.CurrentCulture.TextInfo.ToTitleCase(Name);
}
}

  class Program
  {
    static void Main(string[] args)
    {
    var str="suraj pandey";
      Console.WriteLine(str.ToTitleCase());    
    }
  }
}
//Output
//Suraj Pandey
```
Tuple
tuple is used to return multiple value from methods
```C#
public (int,string,double) GetValues()
{
return (10,"Hello",12.50);
}
```
### Dependency Injection 
it is a software design pattern that enables the development of loosely coupled code. Dependency Injection is decoupled the dependent object. objects are instantiated on the run time.
it can be achieved in three types: 
Constructor injection 
method injection 
property injection 

in .net core support, constructor dependency is widely used.

In .NET Core Dependency Injection, the lifetime of a registered service can be controlled using different lifetimes, which are specified when you register the service. The three most common lifetimes are Transient, Scoped, and Singleton. 
#### Transient 
Transient services are created each time they are requested, meaning a new instance is provided every time the service is needed.
 ```c#
// In Startup.cs
public void ConfigureServices(IServiceCollection services)
{
    services.AddTransient<IMyTransientService, MyTransientService>();
}
```

#### Scoped 
Scoped services are created once per request. They are used in the context of a single HTTP request and are shared across all components that participate in the handling of that request.
 ```c#
// In Startup.cs
public void ConfigureServices(IServiceCollection services)
{
    services.AddScoped<IMyTransientService, MyTransientService>();
}
```

#### Singleton
Singleton services are created the first time they are requested and are reused for the lifetime of the application.
 ```c#
// In Startup.cs
public void ConfigureServices(IServiceCollection services)
{
    services.AddSingleton<IMyTransientService, MyTransientService>();
}
```
#### How do you implement a cache in the asp.net core
#### How do you improve the performance of API
Caching is a powerful technique for improving the performance of your ASP.NET Core API by storing frequently requested data in memory. This helps reduce the need to repeatedly fetch data from slower data sources, such as databases or external APIs. ASP.NET Core provides various caching mechanisms that you can leverage to enhance your API's performance. Here's a basic guide on using caching in ASP.NET Core:
####In-Memory Caching:
ASP.NET Core includes an in-memory caching system that stores data in the application's memory. This is suitable for scenarios where you want to cache data for a short duration within the scope of the application.
```c#
//Startup.cs file, within the ConfigureServices method,
services.AddMemoryCache();

//in controller 
private readonly IMemoryCache _memoryCache;

public YourController(IMemoryCache memoryCache)
{
    _memoryCache = memoryCache;
}

public IActionResult Get()
{
    // Check if data is in cache
    if (!_memoryCache.TryGetValue("YourCacheKey", out YourDataModel data))
    {
        // Data not in cache, fetch it from the source
        data = GetDataFromSource();

        // Set the data in cache with a specific expiration time
        _memoryCache.Set("YourCacheKey", data, TimeSpan.FromMinutes(10));
    }

    return Ok(data);
}

```
#### Distributed Caching:
If you have a distributed environment with multiple server instances, you might want to use a distributed cache to share cached data across different servers.
 *install the appropriate NuGet package

```C#
//Startup.cs file, within the ConfigureServices method, configure the 
services.AddDistributedRedisCache(options =>
{
    options.Configuration = "your-redis-connection-string";
    options.InstanceName = "your-instance-name";
});


//Inject IDistributedCache into your controllers or services and use it similarly to in-memory caching.
private readonly IDistributedCache _distributedCache;

public YourController(IDistributedCache distributedCache)
{
    _distributedCache = distributedCache;
}

public IActionResult Get()
{
    // Check if data is in cache
    var cachedData = _distributedCache.GetString("YourCacheKey");

    if (cachedData == null)
    {
        // Data not in cache, fetch it from the source
        var data = GetDataFromSource();

        // Set the data in cache with a specific expiration time
        _distributedCache.SetString("YourCacheKey", SerializeData(data), new DistributedCacheEntryOptions
        {
            AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10)
        });

        return Ok(data);
    }

    return Ok(DeserializeData(cachedData));
}
```
