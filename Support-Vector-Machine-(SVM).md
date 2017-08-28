# SVM
O método Support Vector Machine é um método de classificação supervisionado, ([SVM](http://scikit-learn.org/stable/modules/svm.html)) da biblioteca [scikitlearn](http://scikit-learn.org/), onde possui kernels com varias funções de estatística para realizar a predição das classificações.

## Kernel's

### Linear
O kernel linear possui o método de calculo estatístico regressão linear

#### Definição regressão linear
_"A análise de regressão consiste na realização de uma análise estatística com o
objetivo de verificar a existência de uma relação funcional entre uma variável
dependente com uma ou mais variáveis independentes. Em outras palavras consiste na
obtenção de uma equação que tenta explicar a variação da variável dependente pela
variação do(s) nível(is) da(s) variável(is) independente(s)."_ - INF 162, UFV
#### Formula da regressão linear
![RegressãoLinear](https://wikimedia.org/api/rest_v1/media/math/render/svg/1f1cbe971adbd9725bc7e067ed89a3dccd548dc7)

Yi - Variável explicada (dependente), é o valor que se quer atingir.

Alpha - É uma constante, que representa a interceptação da reta com o eixo vertical.

Beta - É outra constante, que representa o declive(coeficiente angular)da reta.

Xi- Variável explicativa (independente), representa o fator explicativo na equação.

Epsilon - Variável que inclui todos os factores residuais mais os possíveis erros de medição. O seu comportamento é aleatório, devido à natureza dos factores que encerra.
