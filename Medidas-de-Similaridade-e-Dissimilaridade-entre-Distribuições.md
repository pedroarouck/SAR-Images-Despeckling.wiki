## Descrição
Este conjunto de funções calcula diversas métricas para medir a similaridade ou dissimilaridade entre distribuições de probabilidade \(p\) e \(q\). Cada função é projetada para atender a diferentes requisitos e características das distribuições.

As métricas implementadas incluem divergências (Kullback-Leibler, Rényi, Jensen-Shannon) e distâncias (Hellinger, Bhattacharyya, entre outras).

---

## Funções Implementadas

### Função Auxiliar: `prepare_distributions`
```python
def prepare_distributions(p, q):
    """
    Normaliza e prepara duas distribuições para cálculos de métricas.

    Args:
        p (array-like): Primeira distribuição.
        q (array-like): Segunda distribuição.

    Returns:
        tuple: Distribuições normalizadas e suavizadas.
    """
```
#### Funcionalidade:
1. Normaliza as distribuições para garantir que somem 1.
2. Verifica se as distribuições têm o mesmo tamanho e não contêm valores negativos.
3. Suaviza os valores com um limite inferior (\(1 \times 10^{-10}\)) para evitar problemas numéricos.

---

### Divergência de Kullback-Leibler
```python
def kullback_leibler_divergence(p, q):
    """
    Calcula a Divergência de Kullback-Leibler entre duas distribuições.

    Args:
        p (array-like): Primeira distribuição de probabilidade.
        q (array-like): Segunda distribuição de probabilidade.

    Returns:
        float: Divergência de Kullback-Leibler.
    """
```
- **Fórmula**: 
  \[ D_{KL}(P \parallel Q) = \sum_i P(i) \log \frac{P(i)}{Q(i)} \]
- **Uso**: Mede a diferença entre duas distribuições de forma assimétrica.

---

### Divergência de Rényi
```python
def renyi_divergence(p, q, alpha=0.5):
    """
    Calcula a Divergência de Rényi entre duas distribuições.

    Args:
        p (array-like): Primeira distribuição.
        q (array-like): Segunda distribuição.
        alpha (float): Parâmetro de sensibilidade (>0 e !=1).

    Returns:
        float: Divergência de Rényi.
    """
```
- **Fórmula**: 
  \[ D_{\alpha}(P \parallel Q) = \frac{1}{\alpha - 1} \log \sum_i P(i)^\alpha Q(i)^{1-\alpha} \]
- **Uso**: Generaliza a divergência de Kullback-Leibler com o parâmetro \(\alpha\).

---

### Distância de Hellinger
```python
def hellinger_distance(p, q):
    """
    Calcula a Distância de Hellinger entre duas distribuições.

    Args:
        p (array-like): Primeira distribuição.
        q (array-like): Segunda distribuição.

    Returns:
        float: Distância de Hellinger.
    """
```
- **Fórmula**: 
  \[ H(P, Q) = \frac{1}{\sqrt{2}} \sqrt{\sum_i (\sqrt{P(i)} - \sqrt{Q(i)})^2} \]
- **Uso**: Mede similaridade entre distribuições de forma simétrica.

---

### Distância de Bhattacharyya
```python
def bhattacharyya_distance(p, q):
    """
    Calcula a Distância de Bhattacharyya entre duas distribuições.

    Args:
        p (array-like): Primeira distribuição.
        q (array-like): Segunda distribuição.

    Returns:
        float: Distância de Bhattacharyya.
    """
```
- **Fórmula**: 
  \[ B(P, Q) = -\log \sum_i \sqrt{P(i) Q(i)} \]
- **Uso**: Mede a sobreposição entre distribuições.

---

### Divergência de Jensen-Shannon
```python
def jensen_shannon_divergence(p, q):
    """
    Calcula a Divergência de Jensen-Shannon entre duas distribuições.

    Args:
        p (array-like): Primeira distribuição.
        q (array-like): Segunda distribuição.

    Returns:
        float: Divergência de Jensen-Shannon.
    """
```
- **Fórmula**: 
  \[ D_{JS}(P \parallel Q) = \frac{1}{2} D_{KL}(P \parallel M) + \frac{1}{2} D_{KL}(Q \parallel M) \]
  onde \( M = \frac{P + Q}{2} \).
- **Uso**: Simétrica e mais estável que a divergência de Kullback-Leibler.

---

### Distância Aritmético-Geometrica
```python
def arithmetic_geometric_distance(p, q):
    """
    Calcula a Distância Aritmético-Geometrica entre duas distribuições.

    Args:
        p (array-like): Primeira distribuição.
        q (array-like): Segunda distribuição.

    Returns:
        float: Distância Aritmético-Geometrica.
    """
```
- **Fórmula**: 
  \[ \text{AGD}(P, Q) = \sum_i |\frac{P(i) + Q(i)}{2} - \sqrt{P(i) Q(i)}| \]
- **Uso**: Mede discrepâncias entre médias aritmética e geométrica.

---

### Distância Triangular
```python
def triangular_distance(p, q):
    """
    Calcula a Distância Triangular entre duas distribuições.

    Args:
        p (array-like): Primeira distribuição.
        q (array-like): Segunda distribuição.

    Returns:
        float: Distância Triangular.
    """
```
- **Fórmula**: 
  \[ T(P, Q) = \sum_i \frac{(P(i) - Q(i))^2}{P(i) + Q(i)} \]
- **Uso**: Avalia discrepâncias relativas entre distribuições.

---

### Distância Média Harmônica
```python
def harmonic_mean_distance(p, q):
    """
    Calcula a Distância Média Harmônica entre duas distribuições.

    Args:
        p (array-like): Primeira distribuição.
        q (array-like): Segunda distribuição.

    Returns:
        float: Distância Média Harmônica.
    """
```
- **Fórmula**: 
  \[ H(P, Q) = \sum_i \frac{2 P(i) Q(i)}{P(i) + Q(i)} \]
- **Uso**: Mede compatibilidade entre distribuições.

---

## Aplicações
- **Processamento de Sinais**: Avaliar diferenças entre distribuições em imagens ou sinais.
- **Modelagem Estatística**: Comparar distribuições em aprendizado de máquina.
- **Validação de Modelos**: Usar métricas para avaliar o desempenho de modelos probabilísticos.

---

## Melhorias Futuras
- **Suporte a Multidimensões**: Adicionar suporte para matrizes e tensores.
- **Visualização**: Criar funções para plotar distribuições e métricas.
- **Parâmetros Customizáveis**: Tornar constantes (como suavização) configuráveis pelo usuário.

---

## Referências
- Divergência de Kullback-Leibler: [Wikipedia](https://en.wikipedia.org/wiki/Kullback%E2%80%93Leibler_divergence)
- Distância de Hellinger: [Wikipedia](https://en.wikipedia.org/wiki/Hellinger_distance)
- Jensen-Shannon Divergence: [Wikipedia](https://en.wikipedia.org/wiki/Jensen%E2%80%93Shannon_divergence)
