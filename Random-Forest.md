# Introdução

Uma Random Forest é um meta-estimador que adapta uma série de árvores de decisão de classificação em várias sub-amostras do conjunto de dados e usa a média para melhorar a precisão preditiva e o controle de _over-fitting_. Para entender a Random Forest é interessante antes entender como funcionam as árvores de decisão. 

# Árvores de Decisão

A árvore de decisão cria modelos de regressão ou classificação sob a forma de uma estrutura de árvore. Ela fragmenta um conjunto de dados em subconjuntos menores e menores, de acordo com os atributos testados. O resultado final é uma árvore com nós de decisão e nós de folha. Um nó de decisão tem dois ou mais ramos, cada um representando valores para o atributo testado. O nó da folha representa uma decisão sobre o alvo numérico. As árvores de decisão podem lidar com dados tanto categóricos como numéricos.

![](http://chem-eng.utoronto.ca/~datamining/dmc/images/Decision_tree_r1.png)



