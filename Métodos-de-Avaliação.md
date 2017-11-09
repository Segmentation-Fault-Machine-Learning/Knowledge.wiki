# Introdução

O algorimo de clusterização KMeans utiliza distâncias euclidianas para ajustar os pontos ao número de clusters pré-definido. O número de clusters é uma variável necessária como input para o método, logo, a necessidade de encontrar o melhor valor de clusters para um dado problema se faz necessário quando se lida com esse contexto. Essa seção tem como finalidade descrever os métodos utilizados para encontrar o melhor valor de K em um intervalo. 

# Método Calinski-Harabasz

O método desenvolvido por Calinski-Harabasz pode ser descrito pela fórmula:

![Imagem](imagens/calinski_formula.png)

Onde:
* k é o número de clusters
* N é o número de pontos dos dados de treinamento
* SSw é a variância interna dos clusters
* SSb é a variância total da amostra