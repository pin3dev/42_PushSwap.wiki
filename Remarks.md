## Stack Filling Order

> 🚨 Note that the head of the first linked list (stack A), i.e. its top, is configured to point to the first value passed through the input.  
It's a strange approach, but one requested by the subject.  

Input example:
```bash
$~ ./push_swap 3 5 2 1 4
```  
Linked list order:
|HEAD| 1º | 2º | 3º | 4º | 5º | Nº |
|----|----|----|----|----|----|----|
| ➡️  |`3` |`5` |`2` |`1` |`4` |`...`|


> 🚨 Also, when moving nodes from the first list (stack A) to the second list (stack B),  
the linked lists should be considered as stacks, only removing and adding from the top (head).

Stack display:

|HEAD| ⤵️ |
|----|----|
|_top_|`3` |
|    |`5` |
|    |`2` |
|    |`1` |
|_base_|`4` |

## Moviments and Stacks

> 🚨 Only two stacks are allowed to use, the original stack A and stack supporting sort B.   
> 🚨 Only internal rotational movements in the stacks and the transfer of nodes from the top between the stacks are permitted. 

|STACK| swap↕️ | reverse-rotate↗️ | rotate↘️ | push➡️ |
|-----|------|----------------|--------|------|
|     |<img src="https://github.com/pin3dev/42_Push_Swap/blob/1631d88f545443ae744824cf0fe2e0b0440d7f15/%3CTutorial%3EPushSwap/general_swap.gif" width="180" height="180" />|<img src="https://github.com/pin3dev/42_Push_Swap/blob/1631d88f545443ae744824cf0fe2e0b0440d7f15/%3CTutorial%3EPushSwap/general_reverserotate.gif" width="180" height="180" /> |<img src="https://github.com/pin3dev/42_Push_Swap/blob/1631d88f545443ae744824cf0fe2e0b0440d7f15/%3CTutorial%3EPushSwap/general_rotate.gif" width="180" height="180" />|<img src="https://github.com/pin3dev/42_Push_Swap/blob/1631d88f545443ae744824cf0fe2e0b0440d7f15/%3CTutorial%3EPushSwap/general_push.gif" width="180" height="180" />  |
|  A  |`sa` |`rra` |`ra` |`pa` |
|  B  |`sb` |`rrb` |`rb` |`pb` |
| A&B |`ss` |`rrr` |`rr` | _none_ |

   [⏮️ *Previous*](https://github.com/pin3dev/42_Push_Swap/wiki/Problem)  
   [*Next* ⏭️](https://github.com/pin3dev/42_Push_Swap/wiki/Resolution)  