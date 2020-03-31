## Pointers

We start off with a discussion on one of the most fundamental topics in C++ ie: **Pointers**.<br>
A pointer is basically a variable which stores the address of another variable. The general form of a pointer variable declaration is: <br>

`data_type *ptr_name;` 

`data_type` is the type of variable who's address can be stored in the pointer `ptr_name`.

 `*`  is known as the **dereference operator** and `&` is known as the **reference operator**.<br>

`&var` gives a reference to/address of the variable var, and `*` can dereference that address to give the value `var` holds.

```code
string club = "IECSE";

cout << club;   // gives value strored in variable club
cout << &club;  // gives address at which variable club is stored

string *ptr;  // declares a pointer which can store address of a string variable

ptr = &club;  // pointer "ptr" is assigned the address of variable "club"
*ptr = club;  // value of "ptr" is assigned the value of variable "club"

cout << *ptr;  // address strored in "ptr" is deferenced and we get output "IECSE"
```

## Dynamic Memory Allocation



