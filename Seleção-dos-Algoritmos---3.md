
## Seleção dos Algoritmos 
Para a escolha dos algoritmos implementados neste problema decidimos usar como base os algoritmos listados no artigo disponível no seguinte link: http://www.cs.bme.hu/~buza/pdfs/gfkl_buza_social_media.pdf . Neste artigo, o autor cita 6 algoritmos:
- MLP   
- KNN   
- RBF Network   
- Linear Regression  
- REP Tree  
- M5P Tree 
 
Dos quais nós decidimos priorizar 4: KNN, Linear Regression, REP Tree e M5P Tree, visto que os outros 2(MLP e RBF Network) envolvem redes neurais, e os modelos previamente escolhidos apresentavam maior simplicidade de implementação.

Após a escolha destes 4 algoritmos acima, houveram algumas mudanças. Decidimos mudar o REP Tree por Random Forest e M5P por Decision Tree, visto que não encontramos a implementação deles prontas.