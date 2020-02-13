```
Memory Layout

Shared
Libraries
---------
Stack
---------
   |
   v

   ^
   |
---------
Heap

---------
Data
---------
Text
---------
---------

Stack: Max of 8MB before segfault. Local vars
Heap: dynamically allocated with malloc, calloc, new. In x86, large objects go higher at the heap, smaller objects go at the bottom and grow up.
Data: statically allocated data; global vars, static vars, string constants
Text/Shared Libraries: read-only, executable machine instructions

Buffer overflow:
You can overwrite parts of a struct by trying to put too many bits into an item 
Note that the null terminator counts as part of the length "/0"

String library:
Don't know what length string to look for

Methods for avoiding stack smashing:
Better input functions (only allows # length)
Gaurd in the stack (non executable)
Canary, randomly put a value in the stack, check that it's the same at the end of the function call. (not perfect)
```
