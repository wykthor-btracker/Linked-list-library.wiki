# Linked lists library wiki
## Quick-reference
* [Moving through the list](#moving-through-the-list)
* [Initializing the elements or list](#initializing-the-elements-or-list)
* [Insertion and removal operations](#insertion-and-removal-operations)
* [Search algorithms](#search-algorithms)
* [Validation](#validation)
* [Operations between nodes](#operations-between-nodes)
* [Sublist generation](#sublist-generation)
* [Sorting algorithms](#sorting-algorithms)
* [List concatenation](#list-concatenation)
## Documentation

### Moving through the list.
```C
node last(node);
```
Returns the last node on the linked list.
***
```C
node firstNode(node);
```
Returns the first node on the linked list.
***
```C
node move(int, node, int);
```
Iterates through the linked list, first argument is used to refer to the number of iterations, second argument is the starting point.
Third argument is the flag used to signal which way, 1 for going towards the end, 0 for going towarsd the start.
***
```C
void iterCall(node cell,void (*func)(node));
```
Receives an starting node and a function as argument, then iterates through the list,
calling the given function, before proceeding to the next element, recursive.
The only condition for the function is that its only argument is a node object.
Ex:
```C
...
void value(node cell)
{
    printf("current value is %d",cell->cont);
}
iterCall(cell,value);
...
```
That would iterate through the list and print the value of each node it passes by.
***
```C
void iterAddr(node);
```
Iterates through a Linked list, but prints out the address of the element, instead of the content.
***
```C
void iter(node);
```
Iterates through a linked list, printing the content of each element before going to the next one, does so recursively.
***
```C
void iterCounter(node);
```
Iterates through a linked list, going from the node given as argument and moving backwards until the head of the list. Recursive.
***

### Initializing the elements or list
```C
void new(int,node);
```
Creates a new element on the linked list, requires a previously defined node to be used as "anchor" for this one.
***
```C
node init(int);
```
Initializes a head for a list, inserting the value passed as argument on the content field.
***
```C
node initList(int);
```
Somewhat specific function to read a input file and generate a list of not-necessarily ordered elements.
***
```C
void close(node cell);
```
Iterates recursively through a list,starting at the given node, purging the elements references from memory. Also doesn't allow for dangling pointers.
***
```C
void removePos(int, node);
```
Not quite sure what i was thinking when making this one, but it starts at the given cell, then recursively goes forward
To the cell n steps away from the starting point, and removes that cell.
***
### Insertion and removal operations
```C
void preInsert(int,node);
```
Inserts a element before the given node as argument, as in the exemple: 
```C
b->c insert(3,c)
``` 
b->d->c. d contains 3.
***
```C
void postInsert(int,node);
```
Inserts a element after the given node as argument, as in the example: b->c
```C
insert(3,c)
```  
b->c->d. d contains 3.
***
```C
void removeCell(node);
```
Removes a cell from the linked list, applying necessary instructions to keep list working.
Ex: a->b->c, remove(b). a->c
***
### Search algorithms
```C
int binarySearch(int,int,int, node);
```
Intermediate function used for the binary search function.
***
```C
int binaryRec(int,int, int,node);
```
Recursive and final function used for the binary search algorithm.
***
```C
node search(int,node);
```
General search function, aplies linear search if link isn't ordered.(Being ordered or not is signaled by the flag on the node.
Applies binary search if link is ordered.
***
```C
void searchAndInsert(int,int,node);
```
First, calls the search(int,node) function to find a value in a list, if it exists.
Then, performs a post-insertion at the node.
This function considers the argument given as the start of the list, so if you give it an element at the middle of the list, it will
Only search through that sublist.
***
```C
void searchAndRemove(int,node);
```
Same as search and Insert, but removes a node, quite self-explanatory.
***
### Validation
```C
int valid(node cell);
```
Checks if a cell isn't initialized by checking if it's actually a NULL pointer.
If it is, returns 1, 0 otherwise.
***
### Operations between nodes
```C
void swapVal(int, int,node);
```
Takes in two intengers as argument, and a starting point.
Searchs through the list for the two arguments, if they exist, and swap their values.
***
```C
void swapCell(node,node);
```
Takes in two nodes as argument, swaps their contents.
***
### Sublist generation
```C
node sub(int, int , node );
```
Takes in an cell, and two values as start and ending points.
If they exist in the list that starts at the cell argument, creates a sublist of the previous list
And return the head of the sublist.
***
### Sorting algorithms
```C
void bubble(node,int,int);
```
Performs a bubble sort on the linked list.
Warning: Very slow on 100+elements list.
***
```C
node separate(node,node);
```
Intermediate function for the Quicksort algorithm here implemented.
***
```C
void quickSort(node,node);
```
Recursive quicksort implementation for linked lists.
Use lists bigger than 1 element because lists with 1 element are already, by definition, sorted.
***
### List concatenation
```C
void joinList(node,node);
```
Takes in any two nodes belonging to diferent lists, and join the needed pointers so they become a single list.
You can give it two nodes of the same list, but that will make it circular, code isn't implemented to deal with circular linked lists.
***