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