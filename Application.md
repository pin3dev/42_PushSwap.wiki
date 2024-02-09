## 2.Algorithm Applied

### 1. Input Checker and List Builder

> ℹ️ Although it is not supposed to deal with inputs in single strings, implementing this was not a big challenge, so I used functions which at this point is already known to all 42 École students. 

   1.1. Take the `char*` and divide it into multiple `char*` by using _"ft_split"_, define by divider one `space`   

   1.2. After division, the arguments are traversed one by one with the aim of selecting the wrong input.    

   1.3. Using the _"ft_atoi"_, the args are transformed (`char*` into `int`)  

   1.4. Finally, stored, one by one of `int` values in nodes, with the _"ft_lstadd_back"_, composing the linked list (_stack A_).

> 🚨 Initially the second linked list (_stack B_) is composed only of the head that points to `NULL`, making it an empty stack.

### 2. Content Checkers
> ℹ️ Once the linked list has been created, it is traversed node by node, checking that the values comply with certain rules 
 
   2.1. Checks if there are any repeated integer values in stack A, using the _"ft_check_doubles"_.  

   2.2. Checks if stack A is already sorted, using the _"ft_check_sorted"_.  

### 3. Sort Type Classifier
> ℹ️ Checks the size of the stack to classify the best sorting type.  

| size | steps |
|:----:|:-----:|
| 2    | `sa`  |
| 3    | `sort_three_case` |
| 4    | `pb`+`sort_three_case` |
| >= 5 | `big_sort_case`+`sort_three_case` |  

> 🚨 The return algorithm from stack A to stack B is called at the end of the case classification 

### 4. Big Sort Algorithm Brain
> ℹ️ I used some features to store important data in the nodes that will automatically determine how the algorithm should run

* **_Feat 1: Index_**  
Ordered sequence of integers starting at `0` spaced one by one up to `N`, referring to the position of the node in the stack, with `0` being the top and `N` the bottom. Important for future "mov_orientation" calculations.  

<p align="center">
  <img src="https://github.com/pin3dev/42_Push_Swap/blob/3cfc09293c6166893dc1013e9399fdcfa811c7b9/%3CTutorial%3EPushSwap/feat_1.jpg" width="300" height="300" />
</p>

* **_Feat 2: Mov_**  
Integer value that determines the shortest distance (in moves) are needed to move the node to the top of the stack.  

<p align="center">
  <img src="https://github.com/pin3dev/42_Push_Swap/blob/3cfc09293c6166893dc1013e9399fdcfa811c7b9/%3CTutorial%3EPushSwap/feat_2.jpg" width="300" height="300" />
</p>


> 🚨 Since the top has `index 0`, for nodes in the _first half_ of the stack the number of moves is their own index (to up moves), and for the rest, it will be the size of the stack minus its index (to down moves). 

* **_Feat 3: Mov_Orientation_**  
Binary value resulting from calculating the shortest distance (in moves) from this node to the top of the stack, with `0` being assigned for `up` moves (`rotation`), and `1` being assigned for `down` moves (`revrot`).  


<p align="center">
  <img src="https://github.com/pin3dev/42_Push_Swap/blob/3cfc09293c6166893dc1013e9399fdcfa811c7b9/%3CTutorial%3EPushSwap/feat_3.jpg" width="300" height="300" />
</p>

* **_Feat 4: Total_Mov_**  
It is the value in integer of moves required, in both stacks, so that the node to be transferred between stacks (`stack A`), and also the destination node (`stack B`), can be moved to the top of their own stacks.


<p align="center">
  <img src="https://github.com/pin3dev/42_Push_Swap/blob/3cfc09293c6166893dc1013e9399fdcfa811c7b9/%3CTutorial%3EPushSwap/feat_4_1.jpg" width="300" height="300" />

  <img src="https://github.com/pin3dev/42_Push_Swap/blob/3cfc09293c6166893dc1013e9399fdcfa811c7b9/%3CTutorial%3EPushSwap/feat_4_2.jpg" width="300" height="300" />

  <img src="https://github.com/pin3dev/42_Push_Swap/blob/3cfc09293c6166893dc1013e9399fdcfa811c7b9/%3CTutorial%3EPushSwap/feat_4_3.jpg" width="300" height="300" />
</p>

> 🚨 In order to optimize the algorithm, the transfer and destination nodes are evaluated for having the same direction of movement, so that the stacks are moved together; if this is the case, the value of the largest is assigned as the "Total_Mov". Otherwise, this is the sum of the individual movements of the two nodes. 

<!--
* **_Dest_Place_**  
It is a pointer to the node in another stack (stack B) which will be the intended destination of the current node (stack A), and is calculated following the rules of the [algorithm](https://github.com/pin3dev/42_Push_Swap/wiki/Algorithm). Although "dest_place" is not a feat, it is important for the future assignment of the "total_mov" feat.  

5.5. Best case
> Após todas atribuições anteriores, o best case percorre toda a stack a tentando encontrar o node com o total mov com menor valor, sendo esse o melhor caso -->


   [⏮️ *Previous*](https://github.com/pin3dev/42_Push_Swap/wiki/Algorithm)  
   [*Next* ⏭️](https://github.com/pin3dev/42_Push_Swap/wiki/Memory)  