## Descrição
A classe `ImageDataset` é um dataset customizado implementado para organizar pares de imagens (ruidosas e limpas) em pipelines de aprendizado de máquina, como treinamento e validação de redes neurais. Essa classe suporta augmentations opcionais e mantém os valores originais das imagens, deixando normalizações para uma etapa posterior.

---

## Implementação

### Código da Classe
```python
import torch
from torch.utils.data import Dataset
from torchvision import transforms

class ImageDataset(Dataset):
    def __init__(self, noisy_images, clean_images, apply_augmentations=False):
        """
        Dataset customizado para pares de imagens ruidosas e limpas.

        Args:
            noisy_images (list or numpy.ndarray): Imagens com ruído.
            clean_images (list or numpy.ndarray): Imagens limpas correspondentes.
            apply_augmentations (bool): Se True, aplica transformações nas imagens.
        """
        # Validar que ambos os conjuntos têm o mesmo tamanho
        if len(noisy_images) != len(clean_images):
            raise ValueError("Os conjuntos 'noisy_images' e 'clean_images' devem ter o mesmo tamanho.")

        self.noisy_images = noisy_images
        self.clean_images = clean_images

        # Configurar transformações (opcionais)
        self.transform = None
        if apply_augmentations:
            self.transform = transforms.Compose([
                transforms.RandomHorizontalFlip(),  # Flip horizontal
                transforms.RandomVerticalFlip(),    # Flip vertical
                transforms.RandomRotation(degrees=20),  # Rotação aleatória de até 20 graus
            ])

    def __len__(self):
        """
        Retorna o número de amostras no dataset.
        """
        return len(self.noisy_images)

    def __getitem__(self, idx):
        """
        Retorna um par de imagens (ruidosa, limpa) no formato tensor.

        Args:
            idx (int): Índice do par de imagens.

        Returns:
            tuple: (imagem_ruidosa, imagem_limpa) no formato tensor.
        """
        noisy = self.noisy_images[idx]
        clean = self.clean_images[idx]

        # Aplicar augmentations se habilitado
        if self.transform:
            noisy = self.apply_transform(noisy)
            clean = self.apply_transform(clean)

        # Converter para tensores e ajustar a ordem dos canais
        noisy = torch.tensor(noisy, dtype=torch.float32).permute(2, 0, 1)
        clean = torch.tensor(clean, dtype=torch.float32).permute(2, 0, 1)

        return noisy, clean

    def apply_transform(self, image):
        """
        Aplica as transformações a uma imagem específica.

        Args:
            image (numpy.ndarray): Imagem a ser transformada.

        Returns:
            numpy.ndarray: Imagem transformada.
        """
        # A transformação espera uma imagem no formato PIL, então convertemos
        image_pil = transforms.ToPILImage()(image)
        transformed_image = self.transform(image_pil)
        return transforms.ToTensor()(transformed_image).permute(1, 2, 0).numpy()
```

---

## Funcionalidades

### Construtor (`__init__`)
- **Validação**:
  - Verifica se os conjuntos `noisy_images` e `clean_images` têm o mesmo tamanho.
  ```python
  if len(noisy_images) != len(clean_images):
      raise ValueError("Os conjuntos 'noisy_images' e 'clean_images' devem ter o mesmo tamanho.")
  ```
- **Manutenção dos valores originais**:
  - Não aplica normalização automática.
- **Augmentations opcionais**:
  - Se `apply_augmentations=True`, ativa transformações aleatórias como flips e rotações.

### Comprimento (`__len__`)
- Retorna o número total de amostras no dataset, necessário para frameworks como PyTorch.

### Acesso a Elementos (`__getitem__`)
- Retorna um par `(imagem_ruidosa, imagem_limpa)` no formato tensor PyTorch.
- Aplica augmentations, se habilitadas.
- Converte imagens para o formato `[canais, altura, largura]`.

### Método Auxiliar: `apply_transform`
- Converte a imagem para o formato PIL, aplica as transformações e retorna ao formato NumPy.
- Garante que augmentations sejam realizadas de maneira consistente.

---

## Exemplo de Uso

```python
from torch.utils.data import DataLoader
import numpy as np

# Dados de exemplo (simulados)
noisy_images = [np.random.rand(128, 128, 3) * 255 for _ in range(10)]  # 10 imagens ruidosas
clean_images = [np.random.rand(128, 128, 3) * 255 for _ in range(10)]  # 10 imagens limpas

# Criar o dataset com augmentations habilitadas
dataset = ImageDataset(noisy_images, clean_images, apply_augmentations=True)

# Criar um DataLoader
data_loader = DataLoader(dataset, batch_size=2, shuffle=True)

# Iterar pelo DataLoader
for noisy, clean in data_loader:
    print("Batch de imagens ruidosas:", noisy.shape)
    print("Batch de imagens limpas:", clean.shape)
```

---

## Aplicações
- **Treinamento de Redes Neurais**:
  - Preparar pares de imagens (ruidosas e limpas) para redes convolucionais.
- **Aumento de Dados**:
  - Aplicar augmentations para melhorar a generalização do modelo.
- **Manutenção dos Dados Originais**:
  - Permitir que transformações, como normalização, sejam aplicadas separadamente.

---

## Erros Comuns
1. **Tamanhos diferentes entre os conjuntos**:
   - Certifique-se de que `noisy_images` e `clean_images` têm o mesmo número de amostras.

2. **Formato inválido das imagens**:
   - As imagens devem estar no formato `[altura, largura, canais]`.

3. **Valores fora da faixa esperada**:
   - Certifique-se de que as imagens não contêm valores que podem causar saturação no treinamento (por exemplo, acima de 255 sem normalização).

---

## Melhorias Futuras
- **Transformações adicionais**:
  - Adicionar suporte a mais augmentations, como cortes aleatórios (random cropping).
- **Suporte a canais únicos**:
  - Adaptar para lidar com imagens em escala de cinza sem necessidade de alterar o pipeline.

---

## Referências
- PyTorch Dataset Documentation: [https://pytorch.org/docs/stable/data.html](https://pytorch.org/docs/stable/data.html)
- TorchVision Transforms: [https://pytorch.org/vision/stable/transforms.html](https://pytorch.org/vision/stable/transforms.html)
