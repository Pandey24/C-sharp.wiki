a collection refers to a data structure that **can hold multiple elements of the same or different data types. Collections are used to store, manipulate, and manage groups of objects**. .NET provides several built-in collection types that you can use in your C# applications. These collections are part of the System.Collections and System.Collections.Generic namespaces and include the following:
[Generic class] (https://www.tutorialsteacher.com/csharp/csharp-generics)

```c#
class DataStore<T>
{
    public T Data { get; set; }
}
//Call a generic  class
DataStore<string> store = new DataStore<string>();
store.Data = "Hello World!";
//store.Data = 123; //compile-time error
class Printer
{
 public void print<T>(T data)
{
Console.WriteLine(data);
}
}
//call
Printer.Print<int>(100);
```
#### 1. Generic Collections:
**Generic means the general form, not specific. In C#, generic means not specific to a particular data type.**
Generic Collections work on the specific type specified in the program, whereas non-generic collections work on the object type. 
in c# generic stored in System.Collection.Generic.
Generic Collections | Description
-- | --
List<T> | Generic   List<T> contains elements of specified type. It grows automatically as   you add elements in it.
Dictionary<TKey,TValue> | Dictionary<TKey,TValue>   contains key-value pairs.
SortedList<TKey,TValue> | SortedList   stores key and value pairs. It automatically adds the elements in ascending   order of key by default.
Queue<T> | Queue<T>   stores the values in FIFO style (First In First Out). It keeps the order in   which the values were added. It provides an Enqueue() method to add values   and a Dequeue() method to retrieve values from the collection.
Stack<T> | Stack<T>   stores the values as LIFO (Last In First Out). It provides a Push() method to   add a value and Pop() & Peek() methods to retrieve values.
Hashset<T> | Hashset<T>   contains non-duplicate elements. It eliminates duplicate elements.

 Non-generic Collections | Usage
-- | --
ArrayList | ArrayList   stores objects of any type like an array. However, there is no need to   specify the size of the ArrayList like with an array as it grows   automatically.
SortedList | SortedList   stores key and value pairs. It automatically arranges elements in ascending   order of key by default. C# includes both, generic and non-generic SortedList   collection.
Stack | Stack   stores the values in LIFO style (Last In First Out). It provides a Push()   method to add a value and Pop() & Peek() methods to retrieve values. C#   includes both, generic and non-generic Stack.
Queue | Queue   stores the values in FIFO style (First In First Out). It keeps the order in   which the values were added. It provides an Enqueue() method to add values   and a Dequeue() method to retrieve values from the collection. C# includes   generic and non-generic Queue.
Hashtable | Hashtable   stores key and value pairs. It retrieves the values by comparing the hash   value of the keys.
BitArray | BitArray   manages a compact array of bit values, which are represented as Booleans,   where true indicates that the bit is on (1) and false indicates the bit is   off (0).



<!--EndFragment-->
</body>

</html>

Array Size is not fixed
Elements can be added/removed at runtime.
**List<T>**
It can grow or shrink in size as needed and is one of the most commonly used collection types in C#. **This is a Indexable collections**

       List<int> lst = new List<int>();
       lst.Add(100);
       lst.Add(200);
       lst.Add(300);
       lst.Add(400);
       foreach (int i in last)
       {
        Response.Write(i+"<br>");
       }

**Dictionary<TKey, TValue>**: A Dictionary<TKey, TValue> is a** key-value pair collection** that allows you to store and retrieve values based on a unique key. It is part of the System.Collections.Generic namespace.

          Dictionary<string, int> ageMap = new Dictionary<string, int>();
          ageMap["Alice"] = 30;
          ageMap["Bob"] = 25;

**Queue<T>:** A Queue<T> is a first-in, first-out (FIFO) collection. Items are added to the back of the queue and removed from the front.

          Queue<string> queue = new Queue<string>();
         queue.Enqueue("First");
         queue.Enqueue("Second");

**Stack<T>: ** A Stack<T> is a last-in, first-out (LIFO) collection. Items are added and removed from the top of the stack.
          Stack<double> stack = new Stack<double>();
      stack.Push(3.14);
      stack.Push(2.718);

**HashSet<T>: ** A HashSet<T> is a collection of unique elements. It ensures that each element is unique and provides efficient operations for testing membership.
            Stack<double> stack = new Stack<double>();
      stack.Push(3.14);
      stack.Push(2.718);

**LinkedList<T>:** A LinkedList<T> is a doubly-linked list that allows for efficient insertions and deletions at both ends of the list.
       LinkedList<int> linkedList = new LinkedList<int>();
      linkedList.AddLast(1);
      linkedList.AddLast(2);

**SortedSet<T>:** A SortedSet<T> is a collection that maintains elements in sorted order. It provides efficient access to the minimum and maximum elements.
             SortedSet<int> sortedNumbers = new SortedSet<int>();
      sortedNumbers.Add(5);
      sortedNumbers.Add(2);

#### Non-Generic Collections:

Arrays: Arrays are a basic form of collection in C#. They can hold elements of the same type and have a fixed size. Arrays are efficient for storing and accessing elements, but their size cannot be changed after creation.
BitArray: A BitArray is a collection of bits that can be manipulated efficiently for tasks such as storing flags or performing bitwise operations.
          
       int[] numbers = { 1, 2, 3, 4, 5 };

#### Difference between Generic & Non Generic collection

Feature | Non-Generic    (Arrays) | Generic    (List<T>)
-- | -- | --
Type   Safety | Not type-safe; elements can be of   any type. | Type-safe; elements are of a   specific type.
Compile-Time   Safety | No compile-time type checking. | Compile-time type checking.
Performance | Generally fast and   memory-efficient. | Slightly less performant due to   boxing and unboxing when dealing with value types. Can be slower for complex   operations.
Size   Flexibility | Fixed size; cannot be changed   after creation. | Dynamic size; can grow or shrink   as needed.
Ease   of Use | Less convenient syntax; requires   explicit casting. | More convenient syntax; no   explicit casting needed.
Readability | Can be less readable due to   casting. | More readable due to type   inference.
Usage | Simple scenarios, where a fixed   size is acceptable. | Preferred in most scenarios due to   flexibility and type safety.
Examples | csharp int[] numbers   = { 1, 2, 3, 4, 5 }; | csharp   List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };



Arrays:
Contiguous Memory:
Arrays store elements in contiguous memory locations. The elements are placed one after another in memory, allowing for efficient direct access to any element using indexing.
Fixed Size:

The size of an array is fixed when it is created. Once allocated, the size cannot be changed. If more space is needed, a new array must be created, and elements must be copied from the old array to the new one.
Element Access:

Elements in an array are accessed using an index. The formula for accessing an element arr[i] is usually based on the size of the elements (e.g., for an array of integers, the formula might be baseAddress + i * sizeof(int)).
Type Homogeneous:

All elements in an array must be of the same type. The type is determined at the time of array creation.
Direct Memory Access:

Arrays allow for direct memory access, making them efficient for tasks that require accessing elements by their index.
List<T> (Generic List):
Dynamic Memory Allocation:

List<T> uses dynamic memory allocation to store its elements. It doesn't require specifying the size upfront, and it can dynamically grow or shrink as elements are added or removed.
Resizing:

When a List<T> exceeds its capacity, it automatically resizes itself to accommodate more elements. This involves allocating a new array, copying existing elements, and updating references.
Element Access:

Elements in a List<T> are accessed using an index, similar to arrays. However, the underlying array may be larger than the actual number of elements to allow for efficient resizing without frequent reallocation.
Type Homogeneous:

Like arrays, all elements in a List<T> must be of the same type. The type is determined by the generic type parameter (T) specified when creating the list.
Additional Overhead:

List<T> introduces some additional overhead compared to arrays due to dynamic resizing and the need to manage the list's internal state.
Memory Layout Comparison:
Arrays:

Contiguous memory layout.
Fixed size.
Efficient direct memory access.
Efficient for operations that rely on direct indexing.
List<T>:

Dynamically managed memory.
Can dynamically grow or shrink.
Overhead due to resizing and internal management.
Efficient for dynamic collections and scenarios where the size may change frequently.
In summary, arrays and List<T> both provide a way to store collections of elements, but their memory layout and management differ. Arrays offer contiguous memory and are fixed in size, while List<T> uses dynamic memory allocation to provide flexibility in size. The choice between them depends on the specific requirements of your application.


