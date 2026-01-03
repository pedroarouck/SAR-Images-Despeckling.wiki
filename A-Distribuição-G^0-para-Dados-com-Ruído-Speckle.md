## Referencial teórico

O conteúdo apresentado nesta página tem como base a **Seção II — *The ($\G^0) Distribution for Speckled Data*** do artigo:

Nascimento, A. D. C.; Cintra, R. J.; Frery, A. C.
*Hypothesis Testing in Speckled Data With Stochastic Distances*.
IEEE Transactions on Geoscience and Remote Sensing, vol. 48, n. 1, p. 373–385, 2010.

Nesta seção, os autores apresentam o modelo estatístico completo da distribuição (G^0) para dados afetados por ruído speckle, incluindo as hipóteses físicas, a formulação probabilística e as propriedades matemáticas do modelo.

## Ruído speckle e modelo multiplicativo

Diferentemente de muitas classes de ruído encontradas em sistemas de imagem óptica, o **ruído speckle** não possui natureza **Gaussiana** nem **aditiva**. Essa característica decorre do fato de que, em sistemas de imageamento coerente, o sinal registrado resulta da interferência de múltiplas contribuições elementares, e não da simples soma de um sinal determinístico com um termo de ruído independente.

No contexto da estatística óptica, o modelo que se mostrou mais bem-sucedido para a análise de dados afetados por speckle é o **modelo multiplicativo**. Esse modelo surge diretamente da **física do processo de formação da imagem** e tem se mostrado particularmente adequado para descrever a distribuição do sinal de retorno em imagens de Radar de Abertura Sintética (SAR).

De acordo com esse modelo, cada elemento da imagem é descrito como a realização de uma variável aleatória ( Z ), denominada **retorno**, definida como o produto de duas variáveis aleatórias independentes:
 $\`
[
Z = X \cdot Y
]
\`$ 
A variável aleatória ( X ) modela o **retroespalhamento do terreno**, incorporando as propriedades físicas e estruturais da superfície observada, enquanto a variável aleatória ( Y ) modela o **ruído speckle**, associado ao processo de aquisição coerente.

Embora sistemas de imagem coerente sejam capazes de fornecer informações complexas em cada pixel, contendo simultaneamente amplitude e fase, na maioria das aplicações práticas utiliza-se apenas a **amplitude** ou a **intensidade** do sinal de retorno. Sem perda de generalidade, neste trabalho considera-se exclusivamente o **formato de intensidade** das imagens.


