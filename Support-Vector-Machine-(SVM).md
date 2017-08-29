# SVM
Uma máquina de vetores de suporte (Support Vector Machine) é um método de aprendizado de máquina, usado para classificação e análise de regressão. "_O SVM padrão toma como entrada um conjunto de dados e prediz, para cada entrada dada, qual de duas possíveis classes a entrada faz parte, o que faz do SVM um classificador linear binário não probabilístico. Dados um conjunto de exemplos de treinamento, cada um marcado como pertencente a uma de duas categorias, um algoritmo de treinamento do SVM constrói um modelo que atribui novos exemplos a uma categoria ou outra_". Os exemplos são representados como pontos no espaço, e então, é encontrada uma linha de separação entre dados de duas classes, comumente chamada de hiperplano, esta linha busca maximizar a distância entre os pontos mais próximos de diferentes classes, os novos exemplos então são preditos como pertencentes a uma categoria baseados em qual o lado do espaço eles são colocados (WIKIPÉDIA, 2017).

![SVM](https://upload.wikimedia.org/wikipedia/commons/3/31/%D7%9E%D7%9B%D7%95%D7%A0%D7%AA_%D7%95%D7%95%D7%A7%D7%98%D7%A8%D7%99%D7%9D_%D7%AA%D7%95%D7%9E%D7%9B%D7%99%D7%9D_%D7%93%D7%95%D7%92%D7%9E%D7%90.jpg)

Na figura acima, há duas classes, separadas pelas cores vermelha e azul. A linha do hiperplano é traçada, e a distância entre os pontos mais próximos de cada classe, chamados de margem (linhas pontilhadas) é maximizada.

Na biblioteca de [SVM](http://scikit-learn.org/stable/modules/svm.html) do [scikitlearn](http://scikit-learn.org/), há diferentes kernels com varias funções de estatística para realizar a predição das classificações.

## Kernel's

### Linear
#### Definição
_"A análise de regressão linear consiste na realização de uma análise estatística com o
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

### Radial Basis Function(RBF)
#### Definição
_"A função de base radial (RBF) é uma função sobre números reais cujos valores dependem apenas da distância a partir da origem, tal que  ![funçãoRBF](https://wikimedia.org/api/rest_v1/media/math/render/svg/d49ba21d60ed2e96b2fd0373ca38f2edcdfc7b3d)  ou, alternativamente, sobre algum outro ponto c, chamado de centro, tal que  ![satisfaçãoRBF](https://wikimedia.org/api/rest_v1/media/math/render/svg/0dae8b844a00003c285cd09a96a6e575b44a846e)  que satisfaça a propriedade  ![propriedadeRBF](https://wikimedia.org/api/rest_v1/media/math/render/svg/6d12a2dacd1864e64507532baaafaa627b6a5f14)  é uma função radial."_

### Polynomial
#### Definição
O kernel polynomial possui o método de regressão não-linear, onde segue os mesmos parametros da função de regressão linear, apenas adicionando um grau quadrático para a variavel dependente(X)

![funçãoPoly](https://wikimedia.org/api/rest_v1/media/math/render/svg/bc6e10cc75097fa66e7e02d6a75491d14a0c4aba)

## Referencias

> Regressão Linear, Capitulo 9 - _http://www.dpi.ufv.br/~peternelli/inf162.www.16032004/materiais/CAPITULO9.pdf_

> Radial Basis Function - _https://en.wikipedia.org/wiki/Radial_basis_function_