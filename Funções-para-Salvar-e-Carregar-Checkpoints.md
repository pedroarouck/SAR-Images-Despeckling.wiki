## Descrição
As funções `save_checkpoint` e `load_checkpoint` permitem salvar e carregar o estado do modelo e do otimizador durante o treinamento. Elas ajudam a evitar a perda de progresso, permitindo retomar o treinamento a partir do ponto em que foi interrompido.

---

## Funções Implementadas

### Função para Salvar Checkpoint
```python
def save_checkpoint(model, optimizer, epoch, filepath):
    """
    Salva o estado atual do modelo, do otimizador e das configurações de treinamento em um arquivo de checkpoint.

    Args:
        model: O modelo a ser salvo.
        optimizer: O otimizador usado no treinamento.
        epoch: O número da época atual.
        filepath: O caminho do arquivo onde o checkpoint será salvo.

    Returns:
        None
    """
    state = {
        'epoch': epoch,
        'model_state_dict': model.state_dict(),
        'optimizer_state_dict': optimizer.state_dict(),
        'lr': optimizer.param_groups[0]['lr'],  # Salvar taxa de aprendizado
    }
    torch.save(state, filepath)
    print(f"Checkpoint salvo em: {filepath}")
```

#### Funcionalidade:
1. **Armazena o estado do treinamento**:
   - Inclui o número da época, os pesos do modelo e o estado do otimizador.
2. **Salva configurações importantes**:
   - A taxa de aprendizado é salva para garantir consistência ao retomar o treinamento.
3. **Gera logs informativos**:
   - Exibe uma mensagem indicando que o checkpoint foi salvo.

---

### Função para Carregar Checkpoint
```python
def load_checkpoint(filepath, model, optimizer=None):
    """
    Carrega o estado salvo do modelo e, opcionalmente, do otimizador a partir de um arquivo de checkpoint.

    Args:
        filepath: O caminho do arquivo de checkpoint.
        model: O modelo para o qual o estado será carregado.
        optimizer: (Opcional) O otimizador para o qual o estado será carregado.

    Returns:
        int: O número da época em que o treinamento foi salvo.
        dict: Configurações adicionais, como taxa de aprendizado.
    """
    if not os.path.exists(filepath):
        raise FileNotFoundError(f"O arquivo {filepath} não foi encontrado.")

    # Carregar o estado salvo
    state = torch.load(filepath)

    # Restaurar o modelo
    model.load_state_dict(state['model_state_dict'])
    print(f"Modelo carregado de: {filepath}")

    # Restaurar o otimizador, se fornecido
    if optimizer is not None:
        optimizer.load_state_dict(state['optimizer_state_dict'])
        print("Estado do otimizador restaurado.")

    # Retornar a época e as configurações adicionais
    return state['epoch'], {'lr': state.get('lr', None)}
```

#### Funcionalidade:
1. **Verifica a existência do arquivo**:
   - Garante que o arquivo de checkpoint existe antes de tentar carregá-lo.
2. **Restaura o estado completo**:
   - Carrega os pesos do modelo e, se fornecido, o estado do otimizador.
3. **Retorna informações úteis**:
   - O número da época e configurações adicionais, como a taxa de aprendizado, são retornados.
4. **Mensagens de Log**:
   - Indica o progresso do carregamento com mensagens no console.

---

## Exemplo de Uso

### Salvando um Checkpoint
```python
# Após cada época
save_checkpoint(model, optimizer, epoch, "checkpoint.pth")
```

### Carregando um Checkpoint
```python
# Restaurar modelo e otimizador
start_epoch, config = load_checkpoint("checkpoint.pth", model, optimizer)
print(f"Treinamento retomado na época {start_epoch + 1}, taxa de aprendizado: {config['lr']}")
```

### Apenas Restaurando o Modelo
```python
# Carregar apenas o modelo
start_epoch, _ = load_checkpoint("checkpoint.pth", model)
print(f"Modelo restaurado na época {start_epoch + 1}")
```

---

## Benefícios
1. **Continuidade do Treinamento**:
   - Permite retomar o treinamento a partir do ponto salvo.
2. **Preservação de Configurações**:
   - Garante que taxas de aprendizado e outros parâmetros sejam mantidos ao retomar o treinamento.
3. **Carregamento Flexível**:
   - O otimizador é opcional, permitindo restaurar apenas o modelo para inferência.

---

## Melhorias Futuras
1. **Compressão Automática**:
   - Compactar o arquivo de checkpoint para economizar espaço.
2. **Verificação de Consistência Avançada**:
   - Validar se o checkpoint corresponde ao modelo esperado (ex.: mesma arquitetura).
3. **Configurações Estendidas**:
   - Salvar mais parâmetros, como o número de batches e a taxa de decaimento do otimizador.

---

## Referências
- Documentação PyTorch: [https://pytorch.org/docs/stable/torch.html#torch.save](https://pytorch.org/docs/stable/torch.html#torch.save)
- Treinamento de Modelos: [https://pytorch.org/tutorials/](https://pytorch.org/tutorials/)
