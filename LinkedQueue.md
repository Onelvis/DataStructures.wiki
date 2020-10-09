Implementation of the a Queue using a Linked list of nodes.

Interfaces: IQueue<T>
  
# Methods

## Enqueue(T)
Adds an element at the end of the Queue.
> ```C#
MyLinkedQueue.Enqueue("So i'm the last here huh?");```
  
Time complexity: **O(1)**.
  
## Dequeue(T)
Removes an element fron the front of the Queue.
> Console.WriteLine(MyLinkedQueue.Dequeue()); //So i'm the last here huh?
  
Time complexity: **O(1)**.
  
## Peek(T)
Shows the value at the front of the Queue without removing it.
> Console.WriteLine(MyLinkedQueue.Peek()); //So i'm the last here huh?
  
Time complexity: **O(1)**.