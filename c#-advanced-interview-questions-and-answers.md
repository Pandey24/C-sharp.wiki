 ### c# advanced interview questions and answers
reference link [c# advanced interview questions and answers](https://www.youtube.com/watch?v=rtOcOJoMaAY&t=37s)
## Type of memory | value type reference type
Memory Type:
In C#, data types are generally categorized into two main groups: value types and reference types. 
Value Types:
Stored in Stack: Value types are typically stored on the stack. The stack is a region of memory that is used for local variables and is managed automatically by the runtime.
Directly Contain Data: Value types directly contain their data, and when you assign a value type to another variable or pass it as a method parameter, a copy of the value is created.
Examples of value types include primitive types like int, float, char, and user-defined structs.

Reference Types:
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
Short-lived Objects (Generation 0):
Objects that are quickly created and become unreachable shortly afterward.Newly created objects start in Generation 0. 
These are collected frequently in Generation 0 garbage collections.
Medium-lived Objects (Generation 1):
Objects that survived one or more garbage collection cycles.
These are promoted to Generation 1.Long-lived Objects (Generation 2):
Objects that have survived multiple garbage collection cycles. These are promoted to Generation 2. basically only global variables are available here 