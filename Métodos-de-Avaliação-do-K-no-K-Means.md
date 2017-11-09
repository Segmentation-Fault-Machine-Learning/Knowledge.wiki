# Calinski Harabasz
Para avaliação do número ideal de clusters, um dos métodos utilizados foi o Calinski Harabasz. Este método refere-se a relação entre a dispersão intra-cluster e a dispersão entre os clusters. Ele é definido por:

![calinski](https://onlinehelp.tableau.com/current/pro/desktop/pt-br/Img/clustering7.png)

Onde,  <br>
**N** refere-se ao número de obserações <br>
**k**, refere-se ao número de clusters <br>
**SSB**, refere-se a soma dos quadrados entre os clusters <br>
**SSW**, refere-se a soma dos quadrados dentro do cluster.

Quanto maior o valor dessa proporção, mais coesos serão os clusters (variação baixa dentro do cluster) e mais distintos/separados serão os clusters individuais (variação alta entre clusters). 

# SSI(Simple Structure Index).