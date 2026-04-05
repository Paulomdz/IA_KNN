# IA_KNN
Projeto de processamento de dados 

pre-processamento:
Como o KNN se baseia estritamente no cálculo de distâncias, atributos com escalas numericamente maiores dominariam o cálculo injustamente
. A padronização ajusta os dados para que tenham média 0 e desvio padrão 1, permitindo que todos os atributos contribuam igualmente para a classificação
resultado:
Melhor Combinação Encontrada: Após testar 60 combinações diferentes (15 valores de K e 4 métricas de distância), a configuração que apresentou o melhor desempenho no conjunto de teste foi o K = [12] utilizando a distância euclidiana, atingindo uma acurácia de aproximadamente 0.77%.
Análise de Overfitting com K Baixo: Sim, tem sinais de overfitting quando o valor de K é muito baixo (especialmente K=1).
