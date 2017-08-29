# Objetivo

Nesta página serão listadas os resultados obtidos através dos testes do parâmetro k do algoritmo
KNN:
* largura flagelo x comprimento flagelo
* volume flagelo x volume corpo

# Introdução

O parâmetro escolhidos para se realizar as alterações foram:
* **k**, esse parâmetro define a quantidade de pontos utilizados para definir a qual agrupamento um determinado ponto pertence.


Em todos os 2 conjuntos de dados foir escolhido uma variacão entre 1 e 15. 

## Resultados Gerais
De modo geral o aumento do parâmetro k não melhorou a taxa de acerto do algoritmo. 

## Resultados Individuais

Os gráficos abaixo mostram a aplicação do algoritmo para quatros features escolhidas
para serem avaliadas.

### largura flagelo x comprimento flagelo

O gráfico abaixo mostra o resultado para a aplicação do método knn para k de 1 até 15
para as as features largura do flagelo e comprimento do flagelo.


Os scores alcançados para cada k é demostrado no gráfico abaixo:


### volume flagelo x volume corpo

O gráfico abaixo mostra o resultado para a aplicação do método knn para k de 1 até 15
para as as features volume do flagelo e volume do corpo.


Os scores alcançados para cada k é demostrado no gráfico abaixo:



#### Resultado

O resultado mostra que utilizar as features de largura do flagelo e comprimento do flagelo 
tem uma melhor taxa de acerto do que o volume do flagelo e volume do corpo. No primeiro
caso foi alcançado uma taxde 98% de acerto enquando no segundo o máximo auferido foi
91%.  

