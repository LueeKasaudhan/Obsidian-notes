gpointer ---> void *
gconstpointer ---> const void *

but gconstpointer != const gpointer

const gpointer --> void * const

reason :-

the location where the qualifier const is used.
- when using the const with void pointer directly --> it makes the data which pointer points to read only.
- the pointer can be reassigned to point to another data but that too will become read only.
- the only thing which can't be done is that the read only data where the pointer points to can't be modified.
- if we tried to modify it forcefully by typecasting it then it will throw error.
- `gconstpointer a` here you cannot modify the read only data which a points to but you can reassign the gconstpointer a to point to another data at another location.
- whereas
- `const gpointer a` here a is constant pointer to a data, data can be modified but the pointer cannot be reassigned.

```
const void *a;
a = "hello world"; --> here the string hello world becomes read only memory.
a = "bye"; --> memory where bye string stored becomes read only, can't modify it
*(char *)a = "hi";
//invalid because it's trying to change the memory where bye string is stored.

void * const b = "hello world";
b = "bye"; invalid--> new memory can't be assigned to constant pointer b.
*(char *)b = "bye"; --->
//valid because it is modifying the same memory location where hello world is stored.


precedence and associativity :-

1. const void *a ;

const precedence higher than *
const gets bind to void making it data of constant void data type.

and now the *a is the pointer to that constant data which is read only and cannot be modified.

2. void * const a;

const precedence higher than *

associativity right to left --> first the vairable becomes the constant and then the dereference operator is applied to it.

it becomes a constant pointer (* const a) which will point to a specific memory which is assigned at the time of declaration.

the memory it points to can be modified but the variable will always point to the same memory.

```



