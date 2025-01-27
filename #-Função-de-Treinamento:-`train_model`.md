## Descrição
A função `train_model` realiza o treinamento e validação de um modelo de aprendizado profundo para remoção de ruído em imagens. Durante o treinamento, as perdas de treinamento e validação são calculadas, além de métricas como PSNR e SSIM. Os resultados são registrados em um arquivo de log para análise posterior, permitindo um monitoramento detalhado do progresso.

---

## Implementação

### Código da Função
```python
import numpy as np
from tqdm import tqdm
import torch

def train_model(model, train_loader, val_loader, criterion, optimizer, num_epochs, device, log_file="training_log.txt"):
    """
    Função para treinar e validar o modelo de redução de ruído.

    Args:
        model: Modelo a ser treinado.
        train_loader: DataLoader para o conjunto de treinamento.
        val_loader: DataLoader para o conjunto de validação.
        criterion: Função de perda.
        optimizer: Otimizador usado para atualizar os pesos.
        num_epochs: Número total de épocas de treinamento.
        device: Dispositivo a ser usado (CPU ou GPU).
        log_file: Nome do arquivo para salvar os logs de treinamento.

    Returns:
        None
    """
    # Abrir o arquivo de log para gravação
    with open(log_file, "w") as log:
        log.write("Epoch,Train_Loss,Val_Loss,PSNR,SSIM\n")  # Cabeçalho do log

        for epoch in range(num_epochs):
            model.train()  # Colocar o modelo em modo de treinamento
            train_loss = 0

            # Etapa de treinamento
            for noisy, clean in tqdm(train_loader, desc=f'Epoch {epoch+1}/{num_epochs}', leave=False):
                noisy, clean = noisy.to(device), clean.to(device)

                # Zerar os gradientes acumulados
                optimizer.zero_grad()

                # Forward pass (obter previsões)
                outputs = model(noisy)

                # Calcular as distribuições p e q para a perda composta
                p = clean.flatten().cpu().numpy() + 1e-10  # Evitar divisão por zero
                q = outputs.detach().flatten().cpu().numpy() + 1e-10

                # Calcular a perda composta
                loss = combined_loss(outputs, clean, p, q)

                # Backward pass (propagação do gradiente)
                loss.backward()
                optimizer.step()  # Atualizar os pesos

                # Acumular a perda total
                train_loss += loss.item() * noisy.size(0)

            # Calcular a perda média no conjunto de treinamento
            train_loss /= len(train_loader.dataset)

            # Etapa de validação
            model.eval()  # Colocar o modelo em modo de avaliação
            val_loss = 0
            psnr_values = []
            ssim_values = []

            with torch.no_grad():  # Desativar o cálculo de gradientes para economizar memória
                for noisy, clean in val_loader:
                    noisy, clean = noisy.to(device), clean.to(device)

                    # Forward pass para validação
                    outputs = model(noisy)

                    # Calcular as distribuições p e q
                    p = clean.flatten().cpu().numpy() + 1e-10
                    q = outputs.flatten().cpu().numpy() + 1e-10

                    # Calcular a perda composta
                    loss = combined_loss(outputs, clean, p, q)
                    val_loss += loss.item() * noisy.size(0)

                    # Calcular PSNR e SSIM
                    clean_np = clean.squeeze().cpu().numpy()
                    outputs_np = outputs.squeeze().cpu().numpy()
                    for c_img, o_img in zip(clean_np, outputs_np):
                        psnr_values.append(psnr(c_img, o_img, data_range=1.0))
                        ssim_values.append(ssim(c_img, o_img, data_range=1.0))

            # Calcular a perda média e as métricas no conjunto de validação
            val_loss /= len(val_loader.dataset)
            avg_psnr = np.mean(psnr_values)
            avg_ssim = np.mean(ssim_values)

            # Exibir os resultados da época
            print(f'Epoch {epoch+1}/{num_epochs}, Train Loss: {train_loss:.4f}, Val Loss: {val_loss:.4f}, '
                  f'PSNR: {avg_psnr:.4f}, SSIM: {avg_ssim:.4f}')

            # Gravar os resultados no arquivo de log
            log.write(f"{epoch+1},{train_loss:.4f},{val_loss:.4f},{avg_psnr:.4f},{avg_ssim:.4f}\n")

            # Salvar um checkpoint do modelo
            save_checkpoint(model, optimizer, epoch, 'checkpoint.pth')
```

---

## Funcionalidades

### Gravação em Log
- **Formato do Arquivo**:
  - Salva as métricas em formato CSV com o seguinte cabeçalho:
    ```
    Epoch,Train_Loss,Val_Loss,PSNR,SSIM
    ```
- **Exemplo de Log**:
    ```
    Epoch,Train_Loss,Val_Loss,PSNR,SSIM
    1,0.1234,0.1102,28.5432,0.9012
    2,0.0987,0.0896,30.1234,0.9123
    ```

### Treinamento e Validação
- **Modo de Treinamento**:
  - O modelo ajusta os pesos com base nos dados do `train_loader` usando retropropagação.
- **Modo de Validação**:
  - Avalia o desempenho do modelo no conjunto de validação sem alterar os pesos.

### Métricas Calculadas
- **Perda**:
  - Calculada usando a função composta `combined_loss`.
- **PSNR (Peak Signal-to-Noise Ratio)**:
  - Avalia a relação entre sinal e ruído (valores mais altos indicam menos ruído).
- **SSIM (Structural Similarity Index Measure)**:
  - Mede a similaridade estrutural entre imagens (valores próximos a 1 indicam alta qualidade).

---

## Exemplo de Uso

```python
# Configuração do modelo, DataLoader e otimizador
model = DenoisingCNN(in_channels=1).to(device)
optimizer = torch.optim.Adam(model.parameters(), lr=0.001)
criterion = nn.MSELoss()
num_epochs = 10

# Treinamento do modelo
train_model(model, train_loader, val_loader, criterion, optimizer, num_epochs, device, log_file="training_log.csv")
```

---

## Benefícios
1. **Gravação em Log**:
   - Permite análise posterior do progresso do treinamento e desempenho.
2. **Monitoramento Completo**:
   - Calcula métricas como PSNR e SSIM a cada época.
3. **Armazenamento Seguro**:
   - Salva checkpoints para evitar perda de progresso no treinamento.

---

## Melhorias Futuras
- **Visualização Automática**:
  - Adicionar gráficos ao final de cada época para acompanhar o progresso.
- **Early Stopping**:
  - Interromper o treinamento automaticamente se a perda de validação não melhorar por várias épocas.

---

## Referências
- PSNR: [https://en.wikipedia.org/wiki/Peak_signal-to-noise_ratio](https://en.wikipedia.org/wiki/Peak_signal-to-noise_ratio)
- SSIM: [https://en.wikipedia.org/wiki/Structural_similarity](https://en.wikipedia.org/wiki/Structural_similarity)
- PyTorch: [https://pytorch.org/docs/stable/index.html](https://pytorch.org/docs/stable/index.html)
