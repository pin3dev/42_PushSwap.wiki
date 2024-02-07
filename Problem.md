## 📃 Subject

Based on version 6 (updated in 2023) of [École 42's commond core project](https://42.fr/en/the-program/software-engineer-degree/),  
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
3. The "PushSwap" program must print out a list of instructions for the moves required for sorting,  
the list being made up of the abbreviations of the moves followed always by a new line.
4. The "PushSwap" program must check for input errors, such as non-integers or empty inputs.

## 💭 The Algorithm