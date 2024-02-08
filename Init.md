### 1. Input Checker and List Builder

> Although it is not supposed to deal with inputs in single strings, implementing this was not a big challenge, so I used functions which at this point is already known to all 42 École students. 

## Input Single String

1. Take the `char*` and divide it into multiple `char*` by using _"ft_split"_, define by divider one `space`   

2. After division, the arguments are traversed one by one with the aim of selecting the wrong input.    

3. Using the _"ft_atoi"_, the args are transformed (`char*` into `int`)  

4. Finally, stored, one by one of `int` values in nodes, with the _"ft_lstadd_back"_, composing the linked list (_stack A_).

> Initially the second linked list (_stack B_) is composed only of the head that points to `NULL`, making it an empty stack.


   [⏮️ *Previous*](https://github.com/pin3dev/42_Push_Swap/wiki/Resolution)  
   [*Next* ⏭️](https://github.com/pin3dev/42_Push_Swap/wiki/Algorithm)  