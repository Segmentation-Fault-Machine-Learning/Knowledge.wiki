# Processo de escolha

Para decisão dos algoritmos, foi utilizado o mesmo [mapa do scikit-learn](http://scikit-learn.org/stable/tutorial/machine_learning_map/index.html) utilizado no problema anterior. No contexto deste problema, uma predição de categoria, com dados supervisionados e textuais, chegou-se as seguintes opções: Naive Bayes, Linear SVC e SGDClassifier.

![Mapa de decisão de algoritmo](https://raw.githubusercontent.com/wiki/Segmentation-Fault-Machine-Learning/Knowledge/imagens/imagem.png)

Algumas pesquisas também levaram a análise do algoritmo Passive Agressive. Os algoritmos analisados serão explicados nos tópicos abaixo e comparados no tópico de resultados.

# Opções analisadas 

## Naive Bayes

### Introdução

O algoritmo de classificação é baseado no teorema de Bayes com uma suposição de independência entre os preditores. Em termos simples, um classificador Naive Bayes assume que a presença de uma característica particular em uma classe não está relacionada com a presença de qualquer outra. Por exemplo, uma fruta pode ser considerada como uma maçã se é vermelha, redonda, e tiver cerca de 3 polegadas de diâmetro. As propriedades - cor, formato, diâmetro - contribuem de forma independente para a probabilidade de que a fruta seja uma maçã e é por isso que o classificador é conhecido como "Naive"(Ingênuo).

O modelo Naive Bayes é fácil de construir e particularmente útil para grandes conjuntos de dados. Além de simples, Naive Bayes é conhecido por ganhar de métodos de classificação altamente sofisticados. 

## Multinomial

O modelo multinomial é uma variante do Naive Bayes muito utilizada para classifição de textos. Essa variante é implementada no scikit-learn e usada para dados distribuidos de forma multinomial. A variante multinomial pode ser usada com contagem de palavras ou com tf-idf.  

O modelo multinomial considera a propabilidade de uma classe como ![a](https://raw.githubusercontent.com/wiki/Segmentation-Fault-Machine-Learning/Knowledge/imagens/vetormultinomial.png), onde  a probabilidade ![s](https://raw.githubusercontent.com/wiki/Segmentation-Fault-Machine-Learning/Knowledge/imagens/termomultinomial.png)  é dada por:

![s](https://raw.githubusercontent.com/wiki/Segmentation-Fault-Machine-Learning/Knowledge/imagens/multinomial.png)

Onde Nyi é o número de vezes que a feature aparece na classe y e Ny é o numero
total de features. O algoritmo polinomial foi escolhido devido a sua capacidade de utilizar
mais de uma feature. No contexto, cada feature representa uma termo encontrado em um documento. 
 
## SGD