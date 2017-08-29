## Processo de julgamento dos algoritmos
___
Para avaliação de qual algoritmo se encaixa melhor ao contexto do problema, é necessário identificar a natureza do problema e de sua solução. No caso do problema das bactérias, o contexto e a solução requisitada, foram classificadas pela equipe como um problema de aprendizagem supervisionada. A aprendizagem supervisionada é usada sempre que se deseja prever um certo resultado de determinadas entradas, quando se possui um conjunto de entradas e saídas relacionadas [1](#bibliografia). A aprendizagem supervisionada irá criar um modelo a partir de conjuntos de entradas e saídas iniciais, que compõe os dados utilizados na fase de treinamento. O objetivo da aprendizagem supervisionada é prever os resultados para conjuntos de entradas nunca vistos [1](#bibliografia). No contexto do problema das bactérias, temos exatamente esse tipo situação, a relação incial entre dados das bactérias e suas respectivas espécies e o objetivo de classificar novas bactérias entre as espécies relacionadas no conjunto inicial de dados.


A aprendizagem supervisionada, possui duas formas principais de 'solução', são elas:

### Classificação

O objetivo principal da classificação é prever o tipo de classe de um conjunto de dados, com base em uma lista pré-definida de possibilidades/classes. A classificação pode ser divida em duas principais: Classificação binária e Classificação multi-classe [1](#bibliografia). Como o próprio nome sugere, a classificação binária tem o simples objetivo de responder sim ou não para uma questão, por exemplo: "Esse e-mail é um span?". Enquanto a classificação multi-classe possui mais de duas opções de classe [1](#bibliografia).



### Regressão

O objetivo principal da regressão é prever um número contínuo, ou como conhecemos na programação, um número flutuante que representa algum valor de interesse da solução [1](#bibliografia). Quando tenta-se prever, por exemplo, o valor de receita de uma empresa dado algumas informações passadas sobre a empresa e o mercado.

___

Na escolha de algoritmos optou-se pela utilização do mapa abaixo disponibilizado pelo próprio scikit-learn, ele leva em consideração diferentes parâmetros para a indicação de um algoritmo, como por exemplo, quantidade de dados, se os dados estão rotulados, propósito do aprendizado, dentre outros:

![Imagem](http://scikit-learn.org/stable/_static/ml_map.png)

O resultado do fluxo percorrido pelo nosso contexto foi: 

![Imagem2](http://i.imgur.com/dpPvTea.jpg)
___

Seguindo o gráfico chegamos aos modelos do KNN e SVC
___

Links:
Imagem : http://scikit-learn.org/stable/tutorial/machine_learning_map/index.html<br>
Sklearn : http://scikit-learn.org/stable/index.html

### Bibliografia 
[1] -  Machine Learning Algorithms and Applications - (Mohssen Mohammed, Muhammad Badruddin Khan, Eihab Bashier Mohammed Bashier, CRC Press, 2017)