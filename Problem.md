## 📃 Subject

Based on [version 6 subject](https://github.com/pin3dev/42_Push_Swap/blob/1631d88f545443ae744824cf0fe2e0b0440d7f15/%3CTutorial%3EPushSwap/Push_Swap_subject.en.pdf) (updated in 2023) of [École 42's commond core](https://42.fr/en/the-program/software-engineer-degree/) project,  
PushSwap's construction parameters and objectives are as follows:
1. Receive a list of integers that fills stack A,  
according to the order in which they were entered into stdin  
> *Fill order:* The first integer passed must be the last one inserted into stack A (first number at the top)
2. Sort all elements in stack A in ascending order, using as few moves as possible  
 > *Allowed use of memory:* Only two stacks are allowed (original stack A and stack supporting sort B)  
 > *Allowed moves:*
 > * Moves within stacks: swap, rotate and reverse-rotate (`sa`, `sb`, `ra`, `rb`, `rra`, `rrb`)  
 > * Moves between stacks: push (`pa`, `pb`)  
 > * Paired moves of stacks: swap, rotate and reverse-rotate (`ss`, `rr`, `rrr`)  
<img src="https://github.com/pin3dev/42_Push_Swap/blob/94dfd033843aa6def89e3909df70255373530c65/%3CTutorial%3EPushSwap/general_push.gif" width="200" height="200" />   
<img src="https://github.com/pin3dev/42_Push_Swap/blob/94dfd033843aa6def89e3909df70255373530c65/%3CTutorial%3EPushSwap/general_swap.gif" width="200" height="200" /> 
<img src="https://github.com/pin3dev/42_Push_Swap/blob/94dfd033843aa6def89e3909df70255373530c65/%3CTutorial%3EPushSwap/general_rotate.gif" width="200" height="200" /> 
<img src="https://github.com/pin3dev/42_Push_Swap/blob/94dfd033843aa6def89e3909df70255373530c65/%3CTutorial%3EPushSwap/general_reverserotate.gif" width="200" height="200" />  
  

3. The "PushSwap" program must print out a list of instructions for the moves required for sorting,  
the list being made up of the abbreviations of the moves followed always by a new line.
4. The "PushSwap" program must check for input errors, such as non-integers or empty inputs.
5. At the end of the program, all memory dynamically allocated must be freed, avoiding memory leaks.