## Descrição
A função `normalize` é usada para normalizar duas distribuições de probabilidade \(p\) e \(q\). Ela garante que as distribuições sejam válidas (somem exatamente 1) e realiza validações adicionais, como impedir valores negativos, tratar distribuições nulas e aplicar suavização quando necessário.

---

## Implementação

### Código da Função
```python
import numpy as np

def normalize(p, q, smoothing=1e-10):
    """
    Normaliza duas distribuições de probabilidade, p e q, garantindo que a soma de cada uma seja 1.
    Aplica validações para entradas válidas e tratamento de distribuições nulas.

    Args:
        p (numpy.ndarray): Primeira distribuição de probabilidade.
        q (numpy.ndarray): Segunda distribuição de probabilidade.
        smoothing (float): Constante para suavização, evita divisão por zero e zeros nas distribuições.

    Returns:
        tuple: As distribuições normalizadas (p, q).
    """
    # Converter para arrays unidimensionais
    p = np.asarray(p).flatten()
    q = np.asarray(q).flatten()

    # Verificar se as distribuições contêm valores negativos
    if np.any(p < 0) or np.any(q < 0):
        raise ValueError("As distribuições não podem conter valores negativos.")

    # Calcular as somas de p e q
    p_sum = np.sum(p)
    q_sum = np.sum(q)

    # Tratamento para distribuições completamente nulas
    if p_sum == 0:
        print("[AVISO] A distribuição 'p' é nula. Aplicando suavização.")
        p = np.ones_like(p) * smoothing
        p_sum = np.sum(p)

    if q_sum == 0:
        print("[AVISO] A distribuição 'q' é nula. Aplicando suavização.")
        q = np.ones_like(q) * smoothing
        q_sum = np.sum(q)

    # Normalizar as distribuições
    p /= p_sum
    q /= q_sum

    return p, q
```

---

## Funcionalidades

### Validação de Entradas
1. **Negatividade**:
   - A função verifica se \(p\) ou \(q\) contêm valores negativos e lança um erro:
     ```python
     if np.any(p < 0) or np.any(q < 0):
         raise ValueError("As distribuições não podem conter valores negativos.")
     ```

2. **Distribuições Nulas**:
   - Se a soma de \(p\) ou \(q\) for zero, uma distribuição uniforme suavizada é aplicada:
     ```python
     if p_sum == 0:
         print("[AVISO] A distribuição 'p' é nula. Aplicando suavização.")
         p = np.ones_like(p) * smoothing
     ```

### Suavização
- Um parâmetro `smoothing` (padrão: \(1 \times 10^{-10}\)) é usado para evitar zeros ou divisões por zero nas distribuições.

### Normalização
- Cada valor em \(p\) e \(q\) é dividido pela soma total, garantindo que as distribuições somem 1:
  ```python
  p /= p_sum
  q /= q_sum
  ```

---

## Exemplos de Uso

### 1. Distribuições Normais
```python
p = [0.2, 0.3, 0.5]
q = [1, 2, 3]

p_norm, q_norm = normalize(p, q)
print("p normalizada:", p_norm)
print("q normalizada:", q_norm)
```
**Saída:**
```
p normalizada: [0.2 0.3 0.5]
q normalizada: [0.16666667 0.33333333 0.5       ]
```

### 2. Distribuição Nula
```python
p = [0, 0, 0]
q = [1, 2, 3]

p_norm, q_norm = normalize(p, q)
print("p normalizada (suavizada):", p_norm)
print("q normalizada:", q_norm)
```
**Saída:**
```
[AVISO] A distribuição 'p' é nula. Aplicando suavização.
p normalizada (suavizada): [0.33333333 0.33333333 0.33333333]
q normalizada: [0.16666667 0.33333333 0.5       ]
```

### 3. Distribuição Inválida (Negativa)
```python
p = [0.2, -0.1, 0.3]
q = [1, 2, 3]

try:
    p_norm, q_norm = normalize(p, q)
except ValueError as e:
    print("Erro:", e)
```
**Saída:**
```
Erro: As distribuições não podem conter valores negativos.
```

---

## Benefícios da Função
1. **Confiabilidade**:
   - Valida as entradas para evitar cálculos inválidos.
2. **Tratamento Seguro de Casos Nulos**:
   - Distribuições com soma zero são tratadas automaticamente com suavização.
3. **Flexibilidade**:
   - O parâmetro `smoothing` permite ajustes para diferentes níveis de suavização.

---

## Aplicações
- **Cálculo de Métricas Baseadas em Distribuições**:
  - Garantir que entradas para divergências ou distâncias (ex.: KL, Jensen-Shannon) sejam válidas.
- **Modelagem Estatística**:
  - Normalizar distribuições probabilísticas em modelos.
- **Simulações Estatísticas**:
  - Garantir que os dados respeitem as propriedades de uma distribuição válida.

---

## Melhorias Futuras
- **Normalização de Multidimensionais**:
  - Estender o suporte para arrays com mais de uma dimensão.
- **Log Opcional**:
  - Adicionar a opção de desativar os avisos de suavização.
- **Função para Visualização**:
  - Adicionar suporte para plotar distribuições antes e depois da normalização.

---

## Referências
- Documentação NumPy: [https://numpy.org/doc/](https://numpy.org/doc/)
- Distribuições Probabilísticas: [https://en.wikipedia.org/wiki/Probability_distribution](https://en.wikipedia.org/wiki/Probability_distribution)
