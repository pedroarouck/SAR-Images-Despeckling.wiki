### Escolha e Combinação Ideal de Distâncias Estocásticas no Treinamento da CNN

Integrar distâncias estocásticas no treinamento da CNN requer justificar cuidadosamente quais métricas serão usadas e como elas contribuirão para a aprendizagem do modelo. Aqui está a proposta mais detalhada e justificada para uma combinação ideal:

---

#### **Por que combinar distâncias?**
Cada distância estocástica captura diferentes aspectos das discrepâncias entre distribuições de probabilidade. A combinação de múltiplas métricas permite que o modelo:
1. Aprenda a reduzir grandes discrepâncias globais (ex.: desvio geral das distribuições).
2. Preserve nuances locais nas distribuições de probabilidade (ex.: padrões de intensidades em imagens SAR).
3. Balanceie entre um ajuste rígido e uma generalização robusta.

---

#### **Distâncias Selecionadas**

1. **KL Divergence (Divergência de Kullback-Leibler):**  
   - **Motivo da escolha:**  
     Captura discrepâncias globais e penaliza fortemente diferenças significativas. É crucial para garantir que a distribuição das imagens filtradas esteja alinhada com a das imagens originais, especialmente em regiões afetadas pelo ruído speckle.
   - **Contribuição no treinamento:**  
     Força o modelo a ajustar sua saída às características gerais das imagens originais.

---

2. **Jensen-Shannon Divergence (JS Divergence):**  
   - **Motivo da escolha:**  
     Como uma versão simétrica e finita da KL Divergence, traz estabilidade ao treinamento e evita que o modelo seja excessivamente penalizado por discrepâncias extremas.
   - **Contribuição no treinamento:**  
     Ajuda a garantir que o modelo aprenda de forma equilibrada entre as distribuições originais e filtradas.

---

3. **Hellinger Distance:**  
   - **Motivo da escolha:**  
     Mede diferenças geométricas entre distribuições, sendo menos sensível a outliers. Essa métrica complementa as divergências probabilísticas ao fornecer uma perspectiva baseada em similaridades espaciais.
   - **Contribuição no treinamento:**  
     Ajuda o modelo a melhorar em detalhes locais, preservando padrões finos nas imagens.

---

#### **Combinação das Métricas no Treinamento**
A função de perda seria ajustada para incluir essas distâncias, combinadas de maneira ponderada para equilibrar suas contribuições:

```python
loss = mse_loss(output, target) \
       + lambda_kl * kl_divergence(output, target) \
       + lambda_js * js_divergence(output, target) \
       + lambda_hel * hellinger_distance(output, target)
```

- **`mse_loss`**: Erro quadrático médio entre as imagens originais e filtradas, garantindo a reconstrução direta.  
- **Ponderações iniciais sugeridas:**
  - `lambda_kl = 0.5`: Foco em grandes discrepâncias globais.
  - `lambda_js = 0.3`: Suaviza penalizações extremas e promove estabilidade.
  - `lambda_hel = 0.2`: Complementa detalhes locais e padrões geométricos.

---

#### **Justificativa para os Pesos**
1. **KL Divergence como principal componente:**  
   Captura os maiores desvios entre distribuições, essencial em tarefas onde a preservação estatística global é crítica. Por isso, recebe o maior peso inicial.
2. **JS Divergence como estabilizador:**  
   Sua natureza simétrica promove convergência estável e evita penalizações desproporcionais, sendo usada com peso intermediário.
3. **Hellinger Distance como complemento:**  
   Fornece uma visão mais localizada e geométrica, com menor peso para não dominar o comportamento geral do modelo.

---

#### **Potenciais Ajustes e Validação**
- Realizar testes experimentais para ajustar os valores de `lambda_*`, observando o impacto de cada distância no desempenho do modelo.
- Avaliar o modelo usando métricas externas, como PSNR, SSIM e valores individuais das distâncias.

Essa abordagem fornece um treinamento robusto que considera tanto a preservação global quanto os detalhes específicos das imagens, maximizando a eficácia do modelo na remoção de ruído speckle. 