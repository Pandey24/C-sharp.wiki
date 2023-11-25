### collection
a collection refers to a data structure that can hold multiple elements of the same or different data types. Collections are used to store, manipulate, and manage groups of objects. .NET provides several built-in collection types that you can use in your C# applications. These collections are part of the System.Collections and System.Collections.Generic namespaces and include the following:

#### 1. Generic Collections:
Generic Collections work on the specific type specified in the program, whereas non-generic collections work on the object type. 
Specific type
Array Size is not fixed
Elements can be added/removed at runtime.
**List<T>**
It can grow or shrink in size as needed and is one of the most commonly used collection types in C#.

       List<int> lst = new List<int>();
       lst.Add(100);
       lst.Add(200);
       lst.Add(300);
       lst.Add(400);
       foreach (int i in last)
       {
        Response.Write(i+"<br>");
       }

**Dictionary<TKey, TValue>**: A Dictionary<TKey, TValue> is a key-value pair collection that allows you to store and retrieve values based on a unique key. It is part of the System.Collections.Generic namespace.

          Dictionary<string, int> ageMap = new Dictionary<string, int>();
          ageMap["Alice"] = 30;
          ageMap["Bob"] = 25;

**Queue<T>:** A Queue<T> is a first-in, first-out (FIFO) collection. Items are added to the back of the queue and removed from the front.
          Queue<string> queue = new Queue<string>();
queue.Enqueue("First");
queue.Enqueue("Second");

**Stack<T>: **A Stack<T> is a last-in, first-out (LIFO) collection. Items are added and removed from the top of the stack.
          Stack<double> stack = new Stack<double>();
      stack.Push(3.14);
      stack.Push(2.718);

**HashSet<T>: **A HashSet<T> is a collection of unique elements. It ensures that each element is unique and provides efficient operations for testing membership.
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


Non-Generic Collections (e.g., Arrays):
Type Safety:

Non-generic collections, like arrays, are not type-safe at compile-time. You can store elements of any type in an array.
Fixed Type:

The type of elements in an array is fixed at the time of creation. All elements must be of the same type.
Size:

Arrays have a fixed size, and once created, the size cannot be changed.
Performance:

Arrays can be more performant for simple scenarios because they have a fixed size and are optimized for direct element access.
Generic Collections (e.g., List<T>):
Type Safety:

Generic collections offer strong type safety at compile-time. The type of elements is specified when creating the collection, and attempting to add an element of the wrong type results in a compile-time error.
Dynamic Size:

Generic collections, such as List<T>, can dynamically grow or shrink in size, providing more flexibility than arrays.
Flexibility:

You can store elements of different types in a generic collection, allowing for more flexibility in data structures.
Ease of Use:

Generic collections provide more functionality and methods compared to non-generic collections, making them easier to use for common operations like adding, removing, and searching for elements.
LINQ Support:

Generic collections seamlessly integrate with Language Integrated Query (LINQ), providing powerful querying capabilities.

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


