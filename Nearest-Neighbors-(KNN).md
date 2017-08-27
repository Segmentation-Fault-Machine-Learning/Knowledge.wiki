<p align="justify">
O KNN (K-Nearest Neighbors) é um algoritmo de aprendizado supervisionado e não parametrizado, ou seja, ele não prevê uma função antes de treinar com os dados, diferentemente de outros algoritmos como a regressão linear e SVM (Support Vector Machine). Ele é totalmente baseado nos dados fornecidos.
</p>
<p align="justify">
A ideia do algoritmo é bem simples. Poderia ser resumida como “diga-me com quem tu andas e eu direi quem tu és”. Quando se quer saber a que grupo um determinado dado pertence, basta compará-lo com dados próximos a ele. Neste caso, os vizinhos mais próximos (Nearest Neighbors). Então, o novo dado é classificado de acordo com os vizinhos.
</p>
<p align="justify">
O padrão para se calcular a distância entre os dados é a distância euclidiana. Dada pela formula:

<a href="https://www.codecogs.com/eqnedit.php?latex=\sqrt{\sum_{i=1}^{n}(p_{i}&space;-&space;q_{i})^{2}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\sqrt{\sum_{i=1}^{n}(p_{i}&space;-&space;q_{i})^{2}}" title="\sqrt{\sum_{i=1}^{n}(p_{i} - q_{i})^{2}}" /></a>

Onde p e q são os dois pontos que se deseja saber a distância e i é o número de dimensões a se considerar.
</p>
<p align="justify">
Existem duas formas de aplicar esse algoritmo. A primeira delas é determinar o número de vizinhos (k) que se quer consultar para classificar o novo dado. Por exemplo, suponha que ser quer consultar 10 dados vizinhos, utiliza-se k = 10. Outra forma de aplicar o algoritmo é traçando um raio a partir do dado, e o k é igual ao número de dados dentro do raio.
</p>