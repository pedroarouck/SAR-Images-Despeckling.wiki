# Wiki: Interpretação das Distâncias Estocásticas em Imagens SAR

Este documento visa detalhar as distâncias estocásticas utilizadas no projeto, fornecendo contexto, interpretação e significado de seus valores no cenário de remoção de ruído speckle em imagens SAR (Radar de Abertura Sintética).

---

## **1. Kullback-Leibler Divergence (KL Divergence)**
- **Contexto:** Mede o "custo" de usar a distribuição da imagem filtrada ( \( Q \) ) como aproximação da distribuição da imagem original ( \( P \) ). É amplamente empregada em aprendizado de máquina para avaliar diferenças entre distribuições.
- **Valores:**
  - **Baixos:** A distribuição da imagem filtrada preserva bem as informações da imagem original.
  - **Altos:** Indicam que a reconstrução está distante da distribuição original, sugerindo artefatos ou perda de informação.

---

## **2. Rényi Divergence**
- **Contexto:** Generalização da KL Divergence com um parâmetro ( \( \alpha \) ) que ajusta a sensibilidade a desvios. Permite analisar como as discrepâncias variam com pesos atribuídos às diferenças pequenas ou grandes.
- **Valores:**
  - **Baixos:** Pequenas diferenças entre as distribuições mesmo com variações em \( \alpha \), sugerindo um modelo robusto.
  - **Altos:** Mostram que o modelo tem dificuldades em capturar nuances específicas do ruído ou texturas.

---

## **3. Hellinger Distance**
- **Contexto:** Mede a similaridade geométrica entre \( P \) e \( Q \) , menos sensível a outliers. Útil para avaliar quão bem padrões texturais e de intensidade foram preservados.
- **Valores:**
  - **Baixos (próximos de 0):** Características probabilísticas preservadas fielmente.
  - **Altos (próximos de 1):** Falta de correspondência significativa entre distribuições, indicando alterações significativas.

---

## **4. Bhattacharyya Distance**
- **Contexto:** Mede a sobreposição entre distribuições \( P \) e \( Q \) , sendo diretamente ligada à similaridade entre elas.
- **Valores:**
  - **Baixos:** Grande sobreposição entre distribuições, com boa preservação de características estatísticas.
  - **Altos:** Baixa sobreposição, indicando que a filtragem alterou a distribuição significativamente.

---

## **5. Jensen-Shannon Divergence (JS Divergence)**
- **Contexto:** Versão simétrica e suavizada da KL Divergence, avaliando similaridade mótua entre \( P \) e \( Q \) . Sempre finita e mais interpretável.
- **Valores:**
  - **Baixos:** Alta similaridade geral, preservação das características.
  - **Altos:** Divergências significativas, associadas a perda de informações ou reconstrução inadequada.

---

## **6. Arithmetic-Geometric Distance**
- **Contexto:** Baseada na diferença entre as médias aritmética e geométrica, sensível a discrepâncias na escala e forma das distribuições.
- **Valores:**
  - **Baixos:** Preservação da estrutura geral e escala das intensidades.
  - **Altos:** Alterações significativas, como perda de contraste ou introdução de artefatos.

---

## **7. Triangular Distance**
- **Contexto:** Mede diferenças quadráticas normalizadas, intuitiva para avaliar discrepâncias pontuais.
- **Valores:**
  - **Baixos:** Valores das intensidades muito próximos dos originais.
  - **Altos:** Diferenças significativas, associadas a artefatos locais ou erros de reconstrução.

---

## **8. Harmonic Mean Distance**
- **Contexto:** Utiliza a média harmônica das probabilidades, sensível a diferenças extremas.
- **Valores:**
  - **Baixos:** Discrepâncias extremas entre \( P \) e \( Q \) foram minimizadas.
  - **Altos:** Existem regiões críticas onde a fidelidade das características não foi preservada.

---

### **Resumo Geral**
As distâncias estocásticas oferecem uma maneira robusta de avaliar a qualidade da remoção de ruído speckle em imagens SAR, indo além das métricas visuais tradicionais como PSNR e SSIM.
- **Valores baixos**: Indicam boa preservação das características originais, com remoção eficaz do ruído.
- **Valores altos**: Sugerem falhas do modelo em preservar informações cruciais ou introdução de artefatos.

A análise combinada dessas distâncias permite uma compreensão mais profunda da eficácia do modelo em reconstruir imagens SAR sem ruído.

