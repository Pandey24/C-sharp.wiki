## Generic
Generic means the general form, not specific.
In C#, classname<T> ,T is a parameter.

Generic Method

```C#
using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
        var res1 = Cal.AreEquals<int>(10, 5);
        var res2 = Cal.AreEquals<string>("ram", "ram");

        Console.WriteLine(res1);
        Console.WriteLine(res2);
    }
}

public class Cal
{
    public static bool AreEquals<T>(T val1, T val2)
    {
        return val1.Equals(val2);
    }
}
```
* Generic class

```C#
using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
        var res1= Cal<int>.AreEquals(10,5);
var res2=Cal<string>.AreEquals("ram","ram");
        Console.WriteLine (res1);
          Console.WriteLine (res2);
    }
}

public class Cal<T>
{
    public static bool AreEquals(T val1,T val2)
    {
     return val1.Equals(val2);
    }
}


//Example - 2

public class Deserializer<T>
{
public I Deserialiser(string json)
{
return JsonConvert.DeserializedObject<T>(json) 
}
}
```
## Generic interface

**What are the iterators in c#?**

**Difference between IEnumerable, ICollection, and IList** 

There are Generic interfaces used for iteration. these interfaces are available in the System.Collections.Generic

#### IEnumerable<T>:
Purpose: Represents a collection of objects that can be enumerated (iterated) one at a time. **It is the base interface for all generic collections in C#.** It fetches details from the database, in the first hit it retrieves all the data of the table and then applies the filter.
it has a basic feature to iterate through the list of items/objects. It has only one method GetEnumerator which only allows us to read values in the list so here we get only read functionality.

```C#
public interface IEnumerable<out T> : IEnumerable
{
    IEnumerator<T> GetEnumerator();
}
```
#### ICollection<T>:
It implements IEnumberable but it has additional functionality to add/remove items from the list.

```C#
public interface ICollection<T> : IEnumerable<T>, IEnumerable
{
    void Add(T item);
    void Clear();
    bool Contains(T item);
    // ... other methods
}
```

#### IList<T>:
It implements ICollection but it has the additional functionality of indexing items from the list. Supports index-based access to elements.

```C#
public interface IList<T> : ICollection<T>, IEnumerable<T>, IEnumerable
{
    T this[int index] { get; set; }
    int IndexOf(T item);
    void Insert(int index, T item);
    // ... other methods
}
```
for more details [When to use - IEnumerable vs IList vs ICollection?](https://www.youtube.com/watch?v=YYZo1l74JE0)

### Difference between 

**IEnumerable and IQueriable** 

#### IQueryable<T>:
It implements IEnumberable. It retrieves the list from the database as per condition.  Specifically designed for querying data using LINQ with support for deferred execution.

```C#
public interface IQueryable<out T> : IEnumerable<T>, IEnumerable, IQueryable
{
    // ... other members related to LINQ
}

```
for more details [IEnumerable vs IList vs IQueryable](https://www.youtube.com/watch?v=J2u1DmnE9mU)

**Difference between Generic and non-generic.** 
**Difference between List<T> and array. ** 

#### Arrays:
Arrays: Arrays are a basic form of collection in C#. They can hold elements of the same type and have a fixed size. 

```C#
public interface IQueryable<out T> : IEnumerable<T>, IEnumerable, IQueryable
{
    // ... other members related to LINQ
}

```

*Array and Array list

![image](https://github.com/user-attachments/assets/2df3d1b2-ca67-48d7-b0be-3c15433e7f17)



