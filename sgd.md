## Stochastic Gradient Descent (SGD)

O Gradiente Descendente é uma técnica numérica para determinar pontos mínimos e máximos de uma função. Em ML o SGD é utilizado para aproximar funções à um determinado dado.

![imagem 1](imagens/gradiente_img.png)

Nas implementações de algoritmos dentro do *sklearn* o SGD se encontra de várias formas, tanto como otimizador (algoritmo original) quanto modelos lineares e não lineares de aprendizagem.


## **Modelos Lineares**

## SGD Classifier

O [*SGD Classifier*](http://scikit-learn.org/stable/modules/generated/sklearn.linear_model.SGDClassifier.html) é um implementação do *sklearn* de um modelo de aprendizagem linear que aproxima os dados a funções lineares.

Esse módulo é utilizado para regularização de dados dando suporte a regularizações com penalidade, como por exemplo *l1*, *l2* e *elasticnet*.

* l1 e elasticnet: oferece de 'penalidade' à features
* l2: padrão do modelo sklearn, é o regulador padrão para modelos SVMs


Com este módulo podemos regularizar dados aproximando-os a uma função linear de forma prática, porém, em muitos casos essa aproximação não é muito efetiva.

## **Bibliografia**

[1] Ensaio sobre SGD criado por [satishjasthi](https://github.com/satishjasthi) - [link](https://github.com/satishjasthi/linear-regression-sklearn)<br>
[2] Tutorial SGD no sklearn - [link](http://scikit-learn.org/stable/modules/sgd.html)
<br>
[3] Documentação SGDClassifier - [link](http://scikit-learn.org/stable/modules/generated/sklearn.linear_model.SGDClassifier.html)<br>
[4] Referência imagem 1 - [link](https://codesachin.wordpress.com/tag/gradient-descent/)<br>
[5] Gradient Discente Wikipedia - [link](https://pt.wikipedia.org/wiki/M%C3%A9todo_do_gradiente)<br>
