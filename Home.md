### The correctness of Selection Sort:

**Selection Sort** is a straightforward algorithm employed to sort numbers in lists or arrays. Its guts involve frequent iterations through all the keys in a given array. Essentially, the maximum key is sought out by each Selection Sort iteration. We illustrate why Selection Sort always correctly sorts a given array below.

### How Selection Sort Works:

1. **Initial Setup**:
   - When the process begins, the whole list becomes unsorted.
   - In each step, Selection Sort selects the least element from the unsorted portion and puts it in the very starting position. This way, the sorted part of the list grows gradually.

2. **Understanding the Loop Invariant**:
   - A loop invariant is an evident fact that remains true while the algorithm executes.
   - In the case of Selection Sort, when Selection Sort examines an element of an array, Elements before this index are necessarily the smallest-permuted. 
   - As the loop progresses, the bit of sorted data grows, while the bits of unsorted data shrink by that #number at the end.

3. **Correctness Argument**:
   - **First pass**: The algorithm is supposed to go through the entire vector, locate the smallest element, and replace it with the first element. Thus, the first element has been correctly positioned.
   - **Second pass**: The algorithm is now supposed to look into the unsorted portion of the list, locate the smallest among them, and exchange it with the second element.

   Eventually, this process leads to a sorted list.

   It is sensible in that the selection sort guarantees that the small element has been placed somewhere in the first unsorted item. And slowly with each pass, the sorted portion of the list gets built when the next smallest occur in place.

4. **Termination**:
   - In this way, it becomes the overall stopping criterion. There is only one element left in the unsorted portion of the list. Naturally, it is in its place, and this ends the entire architecture of order. 
   - Its pair becomes the success by putting the placement of all other elements at the mercy of the algorithm for an absolute good sort.

### The procedure:

Suppose there is an unsorted array `[5, 2, 9, 1, 5, 6]`.

- **First iteration**: Find the smallest element of that array and swap that first element. The array will become `[1, 2, 9, 5, 5, 6]`.
- **Second iteration**: In that unsorted portion `[2, 9, 5, 5, 6]`, the smallest element is 2, which is in its place. So there is no swapping, making the array `[1, 2, 9, 5, 5, 6]`.
- **Third iteration**: The smallest element in `[9, 5, 5, 6]` are 5, which is swapped with a 9. So the array will be `[1, 2, 5, 9, 5, 6]`.
- **Fourth iteration**: The smallest element in `[9, 5, 6]` is 5, which is swapped with 9. The array becomes `[1, 2, 5, 5, 9, 6]`.
- **Fifth iteration**: The smallest element in `[9, 6]` is 6, which is swapped with 9. The array becomes `[1, 2, 5, 5, 6, 9]`.
- **Final pass**: Since the last element is already in its correct position, the sorting is stopped.

At this point, `[1, 2, 5, 5, 6, 9]` is the fully sorted list.

### Conclusion:

Selection sort is the right approach because it establishes that the list of numbers given is taken, and in each iteration, the smallest unsorted element is fixed in its proper position, thus growing a sorted list. This means as the algorithm ends, all individual elements are placed in the right position, resulting in a sorted list. The whole technique is both simple and effective while guaranteeing that it is always useful on any set of values for sorting.
***


