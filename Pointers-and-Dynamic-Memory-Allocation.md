## Pointers

We start off with a discussion on one of the most fundamental topics in C++ ie: **Pointers**.<br>
A pointer is basically a variable which stores the address of another variable. The general form of a pointer variable declaration is: <br>

`data_type *ptr_name;` 

`data_type` is the type of variable who's address can be stored in the pointer `ptr_name`.

 `*`  is known as the **dereference operator** and `&` is known as the **reference operator**.

`&var` gives a reference to/address of the variable var, and `*` can dereference that address to give the value `var` holds.

```code
string club = "IECSE";

cout << club;   // gives value stored in variable club
cout << &club;  // gives address at which variable club is stored

string *ptr;  // declares a pointer which can store address of a string variable

ptr = &club;  // pointer "ptr" is assigned the address of variable "club"
*ptr = club;  // value of "ptr" is assigned the value of variable "club"

cout << *ptr;  // address stored in "ptr" is dereferenced and we get output "IECSE"
```

## Dynamic Memory Allocation

One of the reasons Pointers are so essential is that they are needed for Dynamic Memory Allocation.<br>
Memory in a program is divided into two parts:<br>

**1. Stack Memory**: All variables declared inside the function will take up memory from the stack. This memory is allocated at compile time and is freed when the variable goes out of scope. Since memory is allocated at compile time, we need to know how much memory has to be allocated before hand.<br>

 **2. Heap Memory**: Heap memory is the part of memory where memory is allocated at runtime. We need this when the memory size required to store certain data is not known beforehand. Dynamic memory allocation also plays an important role in assigning memory for Data Structure objects such as nodes of a Linked List, Trees etc. 

**new** operator is used to assign memory at runtime, and **delete** operator is used to deallocate memory<br>

For more in depth understanding refer to [this](https://www.youtube.com/watch?v=_8-ht2AKyH4) tutorial, and [this](https://www.youtube.com/watch?v=UY2_lLpDu7U) one too.

```code
// dynamically allocate memory on the heap, but the pointer to these memory locations is stored on the stack

int *var = new int;
float *fvar = new float;

// deallocate memory
delete var;
delete fvar;

// dynamically allocate array of size n on the heap
int *arr = new int[n];
delete []arr;
```

