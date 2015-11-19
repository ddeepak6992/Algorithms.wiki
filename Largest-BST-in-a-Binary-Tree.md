This is solved by recursion. Every node asks its two children(sub trees) a tuple of four values (isBST, size, min, max).
* isBST : whether the subtree is a binary search tree
* size : size of the largest binary search tree in that subtree
* min : if it is a BST then the minimum value of all elements in it
* max : if it is a BST then the maximum value of all elements in it  

**Base Cases** : 
* Leaf Node : (True, 1, it's value, it's value)
* If left sub tree is not present : (True, 0, None, -inf)  
* If right sub tree is not present : (True, 0, inf, None) 


    if both L and R are sub trees, and if maxL <= root.value <= minR then  

            return True, sizeL+sizeR+1, minL, maxR