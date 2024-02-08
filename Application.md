## 2.Algorithm Applied
---

ESCREVENDO AVULSO:

1. Input Handler
> (Explicação do input aqui)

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