## 💭 The Algorithm

Although there are several classic sorting algorithms, such as Bubble Sort, Insertion Sort, Merge Sort and Quick Sort, they are not suitable for this project due to their inefficiency in minimizing the number of moves required to sort a list.  

These algorithms can require a significant number of moves, which does not meet the constraints of the project.  
In search of a solution, I came across A. Yigit Ogun [article](https://medium.com/@ayogun/push-swap-c1f5d2d41e97), where he explains the algorithm he created that solves the problem in a simple and exceptional way.

Based on the explanation in this article I was able to build my project, and although I think the article explains the concept very well,  
I'd like to document my application of the concept, which differs in some points from the original.

## 🎰 How it works

### 1. Input Checker and List Builder

Although it is not supposed to deal with inputs in single strings, implementing this was not a big challenge, so I used the function (which at this point is already known to all 42 École students) _"ft_split"_ from the old Libft project   
to split an argument in several arguments (`char*` into `char**`) using space (`32`) as a divider.  

After division, the arguments are traversed one by one with the aim of selecting the wrong input.  
Finally, the args are transformed (`char*` into `int`) through the function, also from Libft, _"ft_atoi"_,  
and stored, one by one, as nodes in the linked list (_stack A_) by the bonus Libft function, _"ft_lstadd_back"_. 

Initially the second linked list (_stack B_) is composed only of the head that points to `NULL`, making it an empty stack.

> 🚨 Note that the _head_ of the first list (stack A), that is, its top, is configured to point to the first integer passed as a parameter.  
It is a strange approach, but requested by the subject.  
> 🚨 As we move nodes from stack A to stack B, the items should be considered as a stack, just removing and adding from the top.

### 2. Turk Algorithm



### 3. Memory Cleaner