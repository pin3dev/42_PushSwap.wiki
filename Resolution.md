## 💭 The Logic

Although there are several classic sorting algorithms, such as Bubble Sort, Insertion Sort, Merge Sort and Quick Sort, they are not suitable for this project due to their inefficiency in minimizing the number of moves required to sort a list.  

These algorithms can require a significant number of moves, which does not meet the constraints of the project.  
In search of a solution, I came across A. Yigit Ogun [article](https://medium.com/@ayogun/push-swap-c1f5d2d41e97), where he explains the algorithm he created that solves the problem in a simple and exceptional way.

Based on the explanation in this article I was able to build my project, and although I think the article explains the concept very well,  
I'd like to document my application of the concept, which differs in some points from the original.


## 🎰 How it works

---

### 1. Input Checker and List Builder

Although it is not supposed to deal with inputs in single strings, implementing this was not a big challenge, so I used the function (which at this point is already known to all 42 École students) _"ft_split"_ from the old Libft project to split an argument in several arguments (`char*` into `char**`) using space (`32`) as a divider.  

After division, the arguments are traversed one by one with the aim of selecting the wrong input.  
Finally, the args are transformed (`char*` into `int`) through the function, also from Libft, _"ft_atoi"_,  
and stored, one by one, as nodes in the linked list (_stack A_) by the bonus Libft function, _"ft_lstadd_back"_. 

Initially the second linked list (_stack B_) is composed only of the head that points to `NULL`, making it an empty stack.

> 🚨 Note that the _head_ of the first list (stack A), that is, its top, is configured to point to the first integer passed as a parameter.  
It is a strange approach, but requested by the subject.  
> 🚨 As we move nodes from stack A to stack B, the items should be considered as a stack, just removing and adding from the top.  


<details>
  <summary><h5>🗺️ Flowchart (Main) </h5></summary>
  <img src="https://github.com/pin3dev/42_Push_Swap/blob/01525439113d4f254801a27cc7f416724c5a38c1/main_feat_push_swap.jpg" width="900" height="900" />
</details>

---

### 2. Algorithm Theory


The Turkish Algorithm has a simple goal: to organize the numbers in stack A in descending order onto stack B and then bring them back to stack A, leaving it in ascending order. Here's the steps how it works:

1. It starts by checking if stack A has more than 3 nodes.
2. If there are more than 3 nodes, it pushes the first 2 nodes to stack B, one after the other, using the `pb` move.
3. With the 2 new nodes in stack B, it determines which node has the `highest` and `lowest` integer _values_, marking them as the "new maximum value" and "new minimum value" in stack B.
4. Next, the algorithm goes into a loop, searching only for the _"best case"_ found by each round, until only 3 nodes remain in stack A.   
It evaluates which node in stack A represents the _"best case"_ by considering the number of movements required in both stacks (`A` and `B`) to place the node in its correct sorted position in stack B, the _"destination position"_. The _"destination position"_ adheres to the following rules:  
  > * _Rule 1:_ If the value of the node in stack A is _less than the minimum_ value or _greater than the current maximum_ value in stack B, it is placed on top of the node with the _highest value_ in stack B so far.  
  > * _Rule 2:_ If the value of the node does _not follow the previous rule_, it is placed _on top_ of the node with the value _immediately lower_ than it in stack B.

> 🚨 Since we work with stacks, and all removal/addition can only be carried out at the top of them, we must then choose the node we want to move from one stack to the other (stack A to stack B), as well as its "destination position" (in stack B), and take them to the top before performing the push movement, and these are the movements considered for the "best case" calculation.

---

### 3. Algorithm Applied

<details>
  <summary><h5>🗺️ Flowchart (Algorithm) </h5></summary>
  <img src="https://github.com/pin3dev/42_Push_Swap/blob/827b28320fd0fec5cf0c3a270c7d2868950e9d14/%3CTutorial%3EPushSwap/big_sort_push_swap.jpg" width="900" height="900" />
</details>

---

### 3. Memory Cleaner