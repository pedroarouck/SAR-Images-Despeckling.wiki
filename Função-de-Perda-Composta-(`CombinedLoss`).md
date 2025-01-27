## Descrição
A classe `CombinedLoss` implementa uma função de perda composta que combina diferentes métricas de perda em uma única métrica total. Ela utiliza pesos aprendíveis para ajustar dinamicamente a importância relativa de cada componente da perda durante o treinamento.

Essa abordagem permite que o modelo aprenda a equilibrar a minimização do erro médio e a diferença entre distribuições probabilísticas.

---

## Implementação

### Código da Classe
```python
import torch
import torch.nn as nn
import torch.nn.functional as F
import numpy as np

class CombinedLoss(nn.Module):
    """
    Função de perda composta com pesos aprendíveis para MSE, KL, Hellinger e Jensen-Shannon.
    """

    def __init__(self):
        super(CombinedLoss, self).__init__()
        # Pesos aprendíveis para as métricas
        self.alpha = nn.Parameter(torch.tensor(0.5, requires_grad=True))  # Peso da Divergência KL
        self.beta = nn.Parameter(torch.tensor(0.3, requires_grad=True))   # Peso da Distância de Hellinger
        self.gamma = nn.Parameter(torch.tensor(0.2, requires_grad=True))  # Peso da Divergência de Jensen-Shannon

    def forward(self, output, target, p, q):
        """
        Calcula a perda composta combinando MSE, KL, Hellinger e Jensen-Shannon.

        Args:
            output (torch.Tensor): Saída predita pelo modelo.
            target (torch.Tensor): Valores reais.
            p (numpy.ndarray): Distribuição verdadeira.
            q (numpy.ndarray): Distribuição predita.

        Returns:
            torch.Tensor: Valor da perda composta.
        """
        # MSE Loss
        mse_loss = F.mse_loss(output, target)

        # Métricas de distribuições
        kl_loss = kullback_leibler_divergence(p, q)
        hellinger_loss = hellinger_distance(p, q)
        js_loss = jensen_shannon_divergence(p, q)

        # Combinação das perdas com pesos aprendíveis
        total_loss = mse_loss + self.alpha * kl_loss + self.beta * hellinger_loss + self.gamma * js_loss

        # Logs detalhados
        print(f"MSE Loss: {mse_loss.item():.6f}, KL Loss: {kl_loss:.6f}, "
              f"Hellinger Loss: {hellinger_loss:.6f}, JS Loss: {js_loss:.6f}")
        print(f"Pesos: Alpha: {self.alpha.item():.3f}, Beta: {self.beta.item():.3f}, Gamma: {self.gamma.item():.3f}")

        return total_loss
```

---

## Uso

### Instanciando a Função de Perda

#### No início do treinamento
Substitua a função de perda usual (ex.: `nn.MSELoss`) por uma instância da classe `CombinedLoss`:
```python
# Criar a instância da classe CombinedLoss
criterion = CombinedLoss()
```

---

### No Loop de Treinamento

#### Antes:
```python
loss = combined_loss(outputs, clean, p, q)
```

#### Depois:
```python
# Usar a instância da classe CombinedLoss
loss = criterion(outputs, clean, p, q)
```

---

## Exemplo Completo de Uso
```python
# Criar a função de perda composta
criterion = CombinedLoss()

# Exemplo de tensores de saída e valores reais
output = torch.rand(4, 1, 128, 128)
target = torch.rand(4, 1, 128, 128)

# Exemplo de distribuições normalizadas
p = np.random.rand(128 * 128)
q = np.random.rand(128 * 128)
p, q = normalize(p, q)

# Calcular a perda composta
loss = criterion(output, target, p, q)
print(f"Perda total: {loss.item():.6f}")
```

---

## Funcionalidades

### Pesos Aprendíveis
- \( \alpha \), \( \beta \), e \( \gamma \) são definidos como `nn.Parameter`, permitindo que o modelo ajuste dinamicamente suas contribuições para a perda composta:
  ```python
  self.alpha = nn.Parameter(torch.tensor(0.5, requires_grad=True))
  self.beta = nn.Parameter(torch.tensor(0.3, requires_grad=True))
  self.gamma = nn.Parameter(torch.tensor(0.2, requires_grad=True))
  ```

### Logs Detalhados
- Durante o treinamento, a função exibe o valor de cada componente da perda e os valores atuais dos pesos:
  ```python
  print(f"MSE Loss: {mse_loss.item():.6f}, KL Loss: {kl_loss:.6f}, "
        f"Hellinger Loss: {hellinger_loss:.6f}, JS Loss: {js_loss:.6f}")
  print(f"Pesos: Alpha: {self.alpha.item():.3f}, Beta: {self.beta.item():.3f}, Gamma: {self.gamma.item():.3f}")
  ```

### Backpropagation Automático
- Os pesos aprendíveis \( \alpha \), \( \beta \), e \( \gamma \) são otimizados junto com os pesos da rede neural principal durante o treinamento.

---

## Benefícios
1. **Pesos Dinâmicos**:
   - Permite que o modelo ajuste automaticamente a importância de cada métrica de perda durante o treinamento.
2. **Análise e Depuração**:
   - Logs detalhados fornecem visibilidade sobre a contribuição de cada componente da perda.
3. **Integração Simples**:
   - Substitui a função de perda padrão sem alterações significativas no código.

---

## Melhorias Futuras
1. **Normalização dos Pesos**:
   - Garantir que os pesos \( \alpha \), \( \beta \), e \( \gamma \) somem 1.
2. **Seleção de Métricas**:
   - Adicionar a possibilidade de ativar/desativar métricas específicas.
3. **Gravação de Logs**:
   - Salvar os logs em um arquivo para análise posterior.

---

## Referências
- Documentação PyTorch: [https://pytorch.org/docs/stable/index.html](https://pytorch.org/docs/stable/index.html)
- Divergência de Kullback-Leibler: [Wikipedia](https://en.wikipedia.org/wiki/Kullback%E2%80%93Leibler_divergence)
- Distância de Hellinger: [Wikipedia](https://en.wikipedia.org/wiki/Hellinger_distance)
