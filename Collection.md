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


