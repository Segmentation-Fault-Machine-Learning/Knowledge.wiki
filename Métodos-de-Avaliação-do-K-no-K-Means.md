# Calinski Harabasz
Para avaliação do número ideal de clusters, um dos métodos utilizados foi o Calinski Harabasz. Este método refere-se a relação entre a dispersão intra-cluster e a dispersão entre os clusters. Ele é definido por:

![calinski](https://onlinehelp.tableau.com/current/pro/desktop/pt-br/Img/clustering7.png)

Onde,  <br>
**N** refere-se ao número de obserações <br>
**k**, refere-se ao número de clusters <br>
**SSB**, refere-se a soma dos quadrados entre os clusters <br>
**SSW**, refere-se a soma dos quadrados dentro do cluster.

Quanto maior o valor dessa proporção, mais coesos serão os clusters (variação baixa dentro do cluster) e mais distintos/separados serão os clusters individuais (variação alta entre clusters). 

# SSI (Simple Structure Index).

O Simple Structure Index combina três elementos que influenciam a interpretabilidade de uma solução: a diferença máxima de cada variável entre os clusters, os tamanhos dos clusters mais contrastantes e o desvio de uma variável nos centros do cluster em comparação com a média geral. Esses três elementos são multiplicativamente combinados e normalizados para dar um valor entre 0 e 1. O máximo valor é o escolhido.

# Silhouette Score:
A silhueta é definida pela formula **(b-a)/max(a,b)** sendo:
- a: distância média entre um ponto e os outros da mesma classe.
- b: distância média entre um ponto e os outros da classe mais próxima.
            
Esse coeficiente esta no intervalo ]-1,1 [ ,sendo que quanto mais próximo de 1 o coeficiente é ótimo e quanto mais perto de -1 o pior, valores perto de 0 podem demonstrar overlapping entre os clusters.

# Referências

[1] WEINGESSEL, Andreas; DIMITRIADOU, Evgenia; DOLNICAR, Sara. An examination of indexes for determining the number of clusters in binary data sets. 1999.

[2] OKSANEN, Jari et al. The vegan package. Community ecology package, v. 10, p. 631-637, 2007.