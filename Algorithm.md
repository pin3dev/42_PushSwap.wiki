## Theory

The Turkish Algorithm has a simple goal:
> ℹ️ To organize the numbers in stack A, push it in descending order into stack B (`pb`) and then bring them back to stack A, leaving it in ascending order (`pa`).  
 
<p align="center">
  <img src="https://github.com/pin3dev/42_Push_Swap/blob/b02e584018bcc0e89a0b3ee5985d71879208705a/%3CTutorial%3EPushSwap/dec.gif" width="300" height="300" />
</p>


## Sorting Types

   ## 1. Big Sort
   > ℹ️ Sorting method for sorting a stack with more than 3 nodes. Here's the steps how the big sort works:

* **_Step 1:_**  
It starts by checking if stack A has more than 3 nodes (because for stacks with only 3 nodes or less, there is an optimized ordering of internal movements).  

* **_Step 2:_**  
If there are more than 3 nodes, it pushes the first 2 nodes to stack B, one after the other, using the `pb` move.  

* **_Step 3:_**  
With the 2 new nodes in stack B, it determines which node has the `highest` and `lowest` integer _values_, marking them as the "new maximum value" and "new minimum value" in stack B.  

* **_Step 4:_**  
Next, the algorithm goes into a loop, searching only for the _"best case"_ to move, found by each round, until only 3 nodes remain in stack A.   
 
> 🚨 It evaluates which node in stack A represents the _"best case"_ by considering the number of movements required in both stacks (`A` and `B`) to place the node in its correct sorted position in stack B, the _"destination position"_.  

<p align="center">
  <img src="https://github.com/pin3dev/42_Push_Swap/blob/3415e5cd6fbd7830b306f2e791b0609437cd0545/%3CTutorial%3EPushSwap/fst_pbs.gif" width="300" height="300" />
</p>



   ### 1.1. Rules

ℹ️ The "destination position" rules:  
 * **_Rule 1:_**  
If the value of the node in stack A is _less than the minimum_ value or _greater than the current maximum_ value in stack B, it is placed on top of the node with the _highest value_ in stack B so far.  
 * **_Rule 2:_**  
If the value of the node does _not follow the previous rule_, it is placed _on top_ of the node with the value _immediately lower_ than it in stack B.  

ℹ️ The “best case” rules:

 * **_Rule 1:_**  
The “best case” will always be the node in stack A with a value that requires fewer moves from stack A to take it to its top and from stack B to take the “destination position” node to its top as well.
> 🚨 Accounting for isolated or joint moves.

## 2. Sort Three

> ℹ️ As already mentioned, for ordering up to 3 nodes it is not necessary to use stack B, with only internal rotation and swap movements being effective in all cases.

| case 1 | case 2 | case 3 | case 4 | case 5 |
|:------:|:------:|:------:|:------:|:------:|
|  `acb` |  `bac` |  `bca` |  `cab` |  `cba` |
| `1`,`3`,`2` | `2`,`1`,`3` | `2`,`3`,`1` | `3`,`1`,`2` | `3`,`2`,`1` |
| `swap`+`rot` | `swap` | `revrot` | `rot` | `swap`+`revrot` |

## 3. Returning Ordination 

> ℹ️ To return from stack B to stack A (`pa`), it’s just moving the number from the top of stack B to its “destination position” on stack A.  

> 🚨 It is important to mention that when returning with nodes from stack B to stack A, the entire “destination position” logic is inverted, with the number always positioned at the top of the number immediately greater than it.  

> 🚨 Checking the minimum and maximum values ​​of the stacks are dispensed, also as the “best case”, with in this part of the algorithm

---


   [⏮️ *Previous*](https://github.com/pin3dev/42_Push_Swap/wiki/Resolution)  
   [*Next* ⏭️](https://github.com/pin3dev/42_Push_Swap/wiki/Application)  