# Arrays
Basic Principle:
  Arrays are contiguous in the memory space

### Indexing
```
  val[x]                // xth value of val
  &(val[y]) = val + y   // gives you the address of the yth element in val
  *(val+i) = val[i]     // dereference at address val+i gives you val[i]
```

### Typedefs
```
  typedef int zip_dig[5]  //type rip_dig is a length 5 integer

  zip_dig cmu = {0, 1, 2, 3, 4}
  zip_dig mit = {3, 2, 1, 5, 4}
```
  return z[digit] ===> translates nicely to assembly code
```   
    movl (%rdi, %rsi, 4), %eax
    %rdi = base address
    %rsi = index
    4 bytes = size of element in array
```

### Array examples
#### Example 1
```
  int A1[3] ==> A1* is ok, gives A1[0]. Sizeof(A1) = 12, size of 3 integers. Sizeof(&(A1)) = 8, size of the pointer. 
  int * A2  ==> A2* is bad, we haven't allocated.
```
#### Example 2 
```
  int A1[3] 
  int *A2[3] ==> Array of pointers. Sizeof(A2) = 24. *A2 = A2[0] = good, sizeof 8. 
  int (*A3)[3] ==> pointer to array of 3. *A3 -> can't do that b/c you could have junk in A3. Legal if A3 = &(A1[0]). 

  A1 = [int][int][int]
  A2 = [pointer][pointer][pointer]
  A3 = pointer
          |
          v
          [int][int][int]
```
"Read from the inside out, but brackets bind tighter than star"
### 2D Arrays
```
T  A[R][C] ==> Array with R rows and C cols, elements of type T
Size: R*C*sizeof(T) bytes
Arrangement: Row-Major ordering. Rows first, then columns

zip_dig pgh[4] = 
{ 
  {0, 1, 2, 3, 4},
  {0, 1, 2, 3, 4},
  {0, 1, 2, 3, 4},
  {0, 1, 2, 3, 4},
}
// Declaring an array of 4 zip digits is equivalent to delcaring 4x5 int array
zip_dig pgh[4] == int pgh[4][5]

// Get the ith row of A
A[i] = A + i * (C * sizeof(T))
pgh[index] ==> returns the address of the beginning of the array (row index)
Assembly code for computing index??

A[i][j] = A + 20*index + 4(dig) = pgh + 4(5*index + dig) //4 = word size, 5 = num cols = row size. 
This time, you need to return a value, so you have to read memory

```
### Multi-level array examples
```
int* univ[3] = {mit, cmu, ucb}
```
univ is an array of 3 pointers that point to university  
Key difference between 2D array and multi-level:  
In 2D array, we used math to get something, no memory access until the end. 2D arrays are continuous in memory.  
In multi-level, we need to dereference to get the last set of elements. (Dereference univ[1] to get to cmu array. Then use math to get jth   row.)
```
int A[16][16]
Address 
```
### Structures
Memory is stored as a block together  
Fields can be of different size  
Will not reorder fields of structure  


Ex: linked list

Things must be aligned in memory
Ints start on 4s
Longs start on 8s
c/int/int/double   ===> BAD!
c---|int|int|----|double

"Your silence tells me you've learned a lot"
