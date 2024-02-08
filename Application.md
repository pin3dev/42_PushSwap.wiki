## 2.Algorithm Applied
---

ESCREVENDO AVULSO:

### 1. Input Checker and List Builder

> Although it is not supposed to deal with inputs in single strings, implementing this was not a big challenge, so I used functions which at this point is already known to all 42 École students. 

## Input Single String

1. Take the `char*` and divide it into multiple `char*` by using _"ft_split"_, define by divider one `space`   

2. After division, the arguments are traversed one by one with the aim of selecting the wrong input.    

3. Using the _"ft_atoi"_, the args are transformed (`char*` into `int`)  

4. Finally, stored, one by one of `int` values in nodes, with the _"ft_lstadd_back"_, composing the linked list (_stack A_).

> Initially the second linked list (_stack B_) is composed only of the head that points to `NULL`, making it an empty stack.

2. Verificador de lista ordenada
> Corre a lista encadeada verificando se a mesma está ordenada ou não

3. Sort Case
> verifica o tamanho da lista para determinar qual o melhor caso de ordenação para ela

4. Sort_3
> apenas chamado para listas com 3 itens não ordenado a

5. Big_sort
> chamado para listas maiores que 3 itens desordenadas

5.1. índex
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