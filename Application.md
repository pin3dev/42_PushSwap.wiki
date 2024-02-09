## 2.Algorithm Applied
---

### 1. Input Checker and List Builder

> ℹ️ Although it is not supposed to deal with inputs in single strings, implementing this was not a big challenge, so I used functions which at this point is already known to all 42 École students. 

   1.1. Take the `char*` and divide it into multiple `char*` by using _"ft_split"_, define by divider one `space`   

   1.2. After division, the arguments are traversed one by one with the aim of selecting the wrong input.    

   1.3. Using the _"ft_atoi"_, the args are transformed (`char*` into `int`)  

   1.4. Finally, stored, one by one of `int` values in nodes, with the _"ft_lstadd_back"_, composing the linked list (_stack A_).

> 🚨 Initially the second linked list (_stack B_) is composed only of the head that points to `NULL`, making it an empty stack.

### 2. Main Checkers
> ℹ️ Once the linked list has been created, it is traversed node by node, checking that the values comply with certain rules 
 
   2.1. Checks if there are any repeated integer values in stack A, using the _"ft_check_doubles"_.  

   2.2. Checks if stack A is already sorted, using the _"ft_check_sorted"_.  

### 3. Sort Cases
> ℹ️ Checks the size of the stack to classify the best sorting type.  

| size | steps |
|:----:|:-----:|
| 2    | `sa`  |
| 3    | `sort_three_case` |
| 4    | `pb`+`sort_three_case` |
| >= 5 | `big_sort_case`+`sort_three_case` |  

> 🚨 The return algorithm from stack A to stack B is called at the end of the case classification 

### 4. Sort_3
> apenas chamado para listas com 3 itens não ordenado a

5. Big_sort
> chamado para listas maiores que 3 itens desordenadas

5.1. Index
> atribui índex aos nodes da stack a e stack b a cada rodada e retorna o tamanho da stack A

5.2. Mov_orientation
> verifica se o no está na primeira ou segunda metade da stack (aplicado para stack a e stack n) e determina a orientação para que com mínimo de movimento ele possa chegar ao topo

5.3. Dest Place
> de acordo com o node pesado encontra seu node de destino na stack externa de acordo com regras mencionadas

5.4 Total mov
> em posse dos dois nos, determina no no que se movimentará a quantidade de movimento necessária para que ele seja posicionado ao topo do seu no de destino, somando os movimentos de ambos e contabilizado também os movimentos conjuntos

5.5. Best case
> Após todas atribuições anteriores, o best case percorre toda a stack a tentando encontrar o node com o total mov com menor valor, sendo esse o melhor caso


   [⏮️ *Previous*](https://github.com/pin3dev/42_Push_Swap/wiki/Algorithm)  
   [*Next* ⏭️](https://github.com/pin3dev/42_Push_Swap/wiki/Memory)  