# Distâncias Estocásticas no Contexto de Filtragem de Ruído Speckle

Este documento visa detalhar as distâncias estocásticas utilizadas no projeto, fornecendo contexto, interpretação e significado de seus valores no cenário de remoção de ruído speckle em imagens SAR (Radar de Abertura Sintética).

As distâncias estocásticas desempenham um papel crucial na avaliação da eficácia de modelos de filtragem de ruído, como as Redes Neurais Convolucionais aplicadas à remoção de ruído speckle em imagens SAR. Abaixo, apresentamos as principais distâncias utilizadas no projeto, juntamente com seu contexto, interpretação e o que seus valores representam.

---

### **1. Kullback-Leibler Divergence (KL Divergence)**  
- **Descrição:**  
  A KL Divergence mede o "custo" de usar a distribuição \( Q \) (imagem filtrada) como uma aproximação da distribuição \( P \) (imagem original). É amplamente usada em aprendizado de máquina para avaliar diferenças entre distribuições de probabilidade.  
  Como imagens SAR têm características complexas e padrões de ruído intrínseco, a KL pode revelar onde o modelo falhou em capturar as nuances dos dados originais.  
- **Valores:**  
  - **Baixos:** Indicam que a imagem filtrada preserva bem a informação da distribuição original, ou seja, o modelo conseguiu capturar a essência das características sem introduzir grandes distorções.  
  - **Altos:** Sugerem que a reconstrução está distante da distribuição original, o que pode significar que o modelo introduziu artefatos ou perdeu informações importantes.

---

### **2. Rényi Divergence**  
- **Descrição:**  
  Uma generalização da KL Divergence, com um parâmetro \( \alpha \) que ajusta a sensibilidade a diferentes tipos de desvios. É útil para explorar como discrepâncias específicas entre \( P \) e \( Q \) variam dependendo do peso dado às diferenças pequenas ou grandes.  
  Em imagens SAR, pode destacar padrões específicos do ruído speckle que são mais difíceis de modelar.  
- **Valores:**  
  - **Baixos:** Indicam que as diferenças entre \( P \) e \( Q \) são mínimas, mesmo ao variar o parâmetro \( \alpha \), sugerindo que o modelo é robusto em várias condições.  
  - **Altos:** Mostram que o modelo tem dificuldades em capturar nuances específicas do ruído ou das texturas da imagem original.

---

### **3. Hellinger Distance**  
- **Descrição:**  
  Mede a similaridade geométrica entre \( P \) e \( Q \), considerando a raiz quadrada das probabilidades. É menos sensível a outliers do que a KL Divergence e é usada quando se deseja uma métrica mais robusta para diferenças pequenas.  
  Em imagens SAR, pode indicar quão bem o modelo preservou padrões texturais e de intensidade.  
- **Valores:**  
  - **Baixos (próximos de 0):** Sugerem que a imagem filtrada preserva fielmente as características probabilísticas da original.  
  - **Altos (próximos de 1):** Indicam uma falta de correspondência significativa entre as distribuições, geralmente associada a falhas do modelo em remover adequadamente o ruído.

---

### **4. Bhattacharyya Distance**  
- **Descrição:**  
  Mede a sobreposição entre \( P \) e \( Q \), sendo diretamente relacionada à similaridade entre distribuições. Quanto maior a sobreposição, mais similares são as distribuições.  
  Em imagens SAR, pode destacar o quão bem o modelo preservou os padrões de intensidade subjacentes às texturas ruidosas.  
- **Valores:**  
  - **Baixos:** Indicam uma grande sobreposição entre as distribuições, sugerindo que o modelo preservou bem as características estatísticas da imagem original.  
  - **Altos:** Apontam uma baixa sobreposição, indicando que a filtragem alterou significativamente a distribuição, possivelmente perdendo detalhes cruciais.

---

### **5. Jensen-Shannon Divergence (JS Divergence)**  
- **Descrição:**  
  Uma versão suavizada e simétrica da KL Divergence, que avalia a semelhança mútua entre \( P \) e \( Q \) usando sua média geométrica. É sempre finita e interpretável em comparação com a KL.  
  Em imagens SAR, é útil para capturar diferenças gerais sem ser influenciada por outliers extremos.  
- **Valores:**  
  - **Baixos:** Indicam alta similaridade entre a imagem original e a filtrada, com uma preservação geral das características.  
  - **Altos:** Mostram divergências significativas, geralmente associadas a uma reconstrução inadequada ou perda de informações.

---

### **6. Arithmetic-Geometric Distance**  
- **Descrição:**  
  Baseia-se na diferença entre as médias aritmética e geométrica das distribuições, fornecendo uma métrica sensível a discrepâncias na escala e forma.  
  Em imagens SAR, pode indicar mudanças globais nas intensidades ou padrões devido à filtragem.  
- **Valores:**  
  - **Baixos:** Sugerem que o modelo manteve a estrutura geral e a escala das intensidades.  
  - **Altos:** Apontam alterações significativas, como perda de contraste ou introdução de artefatos.

---

### **7. Triangular Distance**  
- **Descrição:**  
  Mede as diferenças quadráticas normalizadas entre \( P \) e \( Q \). É uma métrica intuitiva para analisar discrepâncias pontuais.  
  Em imagens SAR, pode revelar onde o modelo falhou em restaurar padrões locais específicos.  
- **Valores:**  
  - **Baixos:** Indicam que os valores das intensidades da imagem filtrada estão muito próximos dos originais.  
  - **Altos:** Mostram grandes diferenças, geralmente relacionadas a artefatos locais ou erros de reconstrução.

---

### **8. Harmonic Mean Distance**  
- **Descrição:**  
  Usa a média harmônica das probabilidades para medir similaridade, sendo mais sensível a diferenças extremas.  
  Em imagens SAR, pode capturar discrepâncias específicas em regiões críticas da imagem, como bordas ou texturas de alto contraste.  
- **Valores:**  
  - **Baixos:** Indicam que mesmo as discrepâncias extremas entre \( P \) e \( Q \) foram minimizadas.  
  - **Altos:** Sugerem que há regiões críticas onde o modelo não conseguiu preservar a fidelidade das características.

---

### **Resumo Final**
- **Valores baixos nas distâncias estocásticas:** Geralmente indicam que o modelo preservou bem as características estatísticas e estruturais da imagem original, removendo o ruído sem causar alterações significativas.  
- **Valores altos:** Apontam falhas do modelo em preservar a distribuição original, introduzindo artefatos, perdendo detalhes importantes ou não removendo adequadamente o ruído.
