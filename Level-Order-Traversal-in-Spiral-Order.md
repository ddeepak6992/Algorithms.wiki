              0+--------+
                        |
+------+1          2<---+
|
+-->3      4   5       6

Level Order Traversal in Spiral Order: 0, 2, 1, 3, 4, 5, 6

We use a queue and an array. Assume we are already at a certain level in the binary tree, then do the following steps:  

1. push all elements in that level from left to right on to the queue
2. pop elements one by one while stack is not empty and
3. for each element insert their children into the array
4. if we printed the previous level in reverse order then print the array in normal fashion and viceversa
5. push all the elements of the array on to the queue
  