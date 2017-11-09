K Means é um método bastante conhecido para analise de clustering em data mining, é este método possui um funcionamento bastante simples que será explicado abaixo.

Primeiro, se define um número K, que significa o número de centróides a serem criados, que no futuro será usado para analisar a similaridade dos dados.

A partir dai são criadas linhas que dividem os centróides, de forma paralela, aproximadamente na metade da distância entre eles.

E então são realizadas N iterações onde se calcula a distância média de todos os pontos que estão no cluster relacionado a determinado centróide, e então muda-se a posição do centróide para o novo ponto que foi calculado, que é a distância média de todos os pontos presentes neste cluster.

Após cada iteração, a linhas que dividem os clusters podem ser recalculadas, visto que a posição dos centróides pode ser alterada, e com essa alteração de linha, alguns pontos podem mudar de cluster. Desta forma, as iterações tem fim quando nenhum ponto muda de cluster, isso acontece quando os centróides param de se mover pois já se encontram na posição central do cluster. 

### Escolhendo a quantidade certa de K

Diante da explicação do método, fica claro a necessidade de escolher um K ótimo. A gráfico de relação entre o número de K de sua alteração no centróide segue um formate de "cotovelo", e a partir daí se originou o *Elbow Method*, que analisa quão significativa foi a iteração usando determinado K, e conforme esse K aumenta, a significância diminui, e quando esta passa a se tornar irrelevante, o algoritmo reconhece como este valor sendo o valor ótimo para K.

