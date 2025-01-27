# Adicionar Ruído Speckle Usando Distribuição Gamma

## Descrição
Esta função adiciona **ruído speckle** às imagens usando a **distribuição Gamma**. Esse método é amplamente utilizado para simular o ruído encontrado em imagens SAR (Synthetic Aperture Radar), que apresenta um comportamento **multiplicativo** e é modelado com base em propriedades estatísticas reais do ruído speckle.

---

## Implementação

### Código da Função
```python
import numpy as np

def add_speckle_noise_gamma(image, L=1):
    """
    Adiciona ruído speckle à imagem usando a distribuição Gamma.

    Args:
        image (numpy.ndarray): Imagem de entrada normalizada (valores entre 0 e 1).
        L (int): Número de looks (determina a intensidade do ruído). L >= 1.

    Returns:
        numpy.ndarray: Imagem com ruído speckle adicionado.
    """
    if L < 1:
        raise ValueError("O número de looks (L) deve ser maior ou igual a 1.")

    # Gerar o ruído speckle usando a distribuição Gamma
    row, col = image.shape
    gamma_noise = np.random.gamma(L, 1.0 / L, (row, col))  # Distribuição Gamma

    # Adicionar o ruído multiplicativo
    noisy_image = image * gamma_noise
    return noisy_image
```

---

## Parâmetros

### Entrada
- **`image`** *(numpy.ndarray)*: Imagem de entrada, normalizada com valores no intervalo [0, 1].
- **`L`** *(int)*: Número de looks, que controla a intensidade do ruído:
  - **Valores baixos de `L`**: Ruído mais intenso e granular.
  - **Valores altos de `L`**: Ruído mais suave e homogêneo.

### Saída
- **`noisy_image`** *(numpy.ndarray)*: Imagem com ruído speckle adicionado.

---

## Como Funciona
1. **Distribuição Gamma**:
   - O ruído speckle é gerado a partir de uma **distribuição Gamma**, modelada pela fórmula:
     
     \[
     \rho(n) = \frac{L^L n^{L-1} e^{-Ln}}{\Gamma(L)}
     \]
     
     Onde:
     - \(L\): Número de "looks".
     - \(n\): Valor do ruído.
     - \(\Gamma(L)\): Função Gamma.

2. **Multiplicação da Imagem**:
   - O ruído é aplicado pixel a pixel, multiplicando os valores da imagem pelo ruído gerado.

---

## Exemplo de Uso

```python
import cv2
import matplotlib.pyplot as plt

# Carregar uma imagem em escala de cinza e normalizar
image = cv2.imread('exemplo.jpg', cv2.IMREAD_GRAYSCALE) / 255.0

# Adicionar ruído speckle com diferentes valores de L
noisy_image_L1 = add_speckle_noise_gamma(image, L=1)
noisy_image_L8 = add_speckle_noise_gamma(image, L=8)

# Mostrar resultados
plt.figure(figsize=(10, 4))
plt.subplot(1, 3, 1)
plt.title('Imagem Original')
plt.imshow(image, cmap='gray')
plt.axis('off')

plt.subplot(1, 3, 2)
plt.title('Ruído Speckle (L=1)')
plt.imshow(noisy_image_L1, cmap='gray')
plt.axis('off')

plt.subplot(1, 3, 3)
plt.title('Ruído Speckle (L=8)')
plt.imshow(noisy_image_L8, cmap='gray')
plt.axis('off')

plt.show()
```

---

## Considerações
1. **Normalização**:
   - Certifique-se de que as imagens de entrada estejam normalizadas no intervalo [0, 1].
   - Após a aplicação do ruído, você pode querer normalizar novamente.

2. **Controle de Intensidade**:
   - Ajuste o parâmetro `L` para simular diferentes condições de ruído speckle:
     - **L = 1**: Ruído mais intenso.
     - **L > 5**: Ruído mais suave.

3. **Validação**:
   - Para manter realismo, imagens SAR reais frequentemente utilizam valores de \(L\) próximos de 4 a 8 dependendo da aplicação.

---

## Aplicações
- **Processamento de Imagens SAR**: Simulação realista de ruído speckle para treinar modelos de redes neurais ou testar algoritmos de filtragem.
- **Pesquisa Acadêmica**: Estudos sobre ruído multiplicativo em imagens de radar.
- **Validação de Algoritmos**: Avaliar a eficácia de filtros de redução de ruído.

---

## Erros Comuns
- **Valores de L inválidos**:
  - Certifique-se de que \(L \geq 1\). Valores menores causam erro.
- **Imagens não normalizadas**:
  - Usar imagens fora do intervalo [0, 1] pode levar a artefatos inesperados ou saturação de pixels.

---

## Referências
- Penna, P. A. A., & Mascarenhas, N. D. A. (2019). "SAR speckle nonlocal filtering with statistical modeling of Haar wavelet coefficients and stochastic distances." *IEEE Transactions on Geoscience and Remote Sensing.*
- Gonzalez, R. C., & Woods, R. E. (2017). *Digital Image Processing.* Pearson.
