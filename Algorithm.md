## 1. Theory


The Turkish Algorithm has a simple goal: 
>To organize the numbers in stack A, push it in descending order into stack B (`pb`) and then bring them back to stack A, leaving it in ascending order (`pa`).  
 
<img src="https://github.com/pin3dev/42_Push_Swap/blob/b02e584018bcc0e89a0b3ee5985d71879208705a/%3CTutorial%3EPushSwap/dec.gif" width="150" height="150" />

## 2. Big Sort - Steps
Here's the steps how the big sort works:

1. It starts by checking if stack A has more than 3 nodes (because for stacks with only 3 nodes or less, there is an optimized ordering of internal movements).  

2. If there are more than 3 nodes, it pushes the first 2 nodes to stack B, one after the other, using the `pb` move.  

3. With the 2 new nodes in stack B, it determines which node has the `highest` and `lowest` integer _values_, marking them as the "new maximum value" and "new minimum value" in stack B.

 > <img src="https://github.com/pin3dev/42_Push_Swap/blob/3415e5cd6fbd7830b306f2e791b0609437cd0545/%3CTutorial%3EPushSwap/fst_pbs.gif" width="150" height="150" />

4. Next, the algorithm goes into a loop, searching only for the _"best case"_ to move, found by each round, until only 3 nodes remain in stack A.   
> 🚨 It evaluates which node in stack A represents the _"best case"_ by considering the number of movements required in both stacks (`A` and `B`) to place the node in its correct sorted position in stack B, the _"destination position"_. 

## 3. Rules

The _"destination position"_ adheres to the following rules:  
 * **_Rule 1:_**  
If the value of the node in stack A is _less than the minimum_ value or _greater than the current maximum_ value in stack B, it is placed on top of the node with the _highest value_ in stack B so far.  
 * **_Rule 2:_**  
If the value of the node does _not follow the previous rule_, it is placed _on top_ of the node with the value _immediately lower_ than it in stack B.

> 🚨 Since we work with stacks, and all removal/addition can only be carried out at the top of them, we must then choose the node we want to move from one stack to the other (stack A to stack B), as well as its "destination position" (in stack B), and take them to the top before performing the push movement, and these are the movements considered for the "best case" calculation.


## 4. Sort 3

As already mentioned, for ordering up to 3 nodes it is not necessary to use stack B, with only internal rotation and swap movements being effective in all cases.

 * **_Case 1:_**  

 * **_Case 2:_**  

 * **_Case 3:_**  

## 5. Gran Finale

To return from stack B to stack A (`pa`) the logic is partially the same, avoiding finding the best case of movement, just moving the number from the top of stack B to its “destination position” on stack A.  

> 🚨 It is important to mention that when returning with nodes from stack B to stack A, the entire “destination position” logic is inverted, with the number always positioned at the top of the number immediately greater than it.  

> 🚨 Checking the minimum and maximum values ​​of the stacks are dispensed with in this part of the algorithm
---


   [⏮️ *Previous*](https://github.com/pin3dev/42_Push_Swap/wiki/Init)  
   [*Next* ⏭️](https://github.com/pin3dev/42_Push_Swap/wiki/Application)  