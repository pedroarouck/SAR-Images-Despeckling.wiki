# Carregar Imagens do BSDS500 com Validação de Erros

## Descrição
Esta função é responsável por carregar imagens em escala de cinza de uma pasta específica, com validação extensiva de erros para garantir que o processo seja robusto e confiável. Ela verifica a existência da pasta, valida os arquivos e trata exceções para evitar interrupções durante a execução.

---

## Implementação

### Código da Função
```python
import os
import cv2

def load_images_from_folder(folder):
    """
    Carrega imagens em escala de cinza de uma pasta e valida erros durante o processo.

    Args:
        folder (str): Caminho para a pasta contendo as imagens.

    Returns:
        list: Lista de arrays numpy representando as imagens carregadas.
    """
    images = []
    if not os.path.exists(folder):
        raise FileNotFoundError(f"A pasta '{folder}' não existe.")
    
    if not os.path.isdir(folder):
        raise NotADirectoryError(f"O caminho '{folder}' não é uma pasta válida.")

    for filename in os.listdir(folder):
        filepath = os.path.join(folder, filename)

        # Verificar se é um arquivo válido
        if not os.path.isfile(filepath):
            print(f"[AVISO] '{filename}' não é um arquivo válido. Ignorando...")
            continue
        
        # Verificar se é uma imagem válida
        if not filename.lower().endswith(('.png', '.jpg', '.jpeg', '.bmp', '.tiff')):
            print(f"[AVISO] '{filename}' não é uma imagem suportada. Ignorando...")
            continue
        
        try:
            # Tentar carregar a imagem em escala de cinza
            img = cv2.imread(filepath, cv2.IMREAD_GRAYSCALE)
            if img is None:
                print(f"[ERRO] Falha ao carregar '{filename}'.")
                continue
            images.append(img)
        except Exception as e:
            print(f"[ERRO] Ocorreu um erro ao carregar '{filename}': {e}")

    if not images:
        raise ValueError("Nenhuma imagem válida foi carregada da pasta especificada.")

    print(f"[INFO] Total de {len(images)} imagens carregadas com sucesso.")
    return images
```

---

## Funcionalidades

### Validações Incluídas
1. **Verificar a existência da pasta:**
   - Garante que a pasta fornecida existe.
   ```python
   if not os.path.exists(folder):
       raise FileNotFoundError
   ```

2. **Confirmar que é uma pasta válida:**
   - Verifica se o caminho especificado é uma pasta.
   ```python
   if not os.path.isdir(folder):
       raise NotADirectoryError
   ```

3. **Ignorar arquivos inválidos:**
   - Ignora entradas que não sejam arquivos.
   ```python
   if not os.path.isfile(filepath):
       continue
   ```

4. **Filtrar extensões suportadas:**
   - Carrega apenas imagens com extensões comuns (como `.png`, `.jpg`, etc.).
   ```python
   if not filename.lower().endswith(('.png', '.jpg', '.jpeg', '.bmp', '.tiff')):
       continue
   ```

5. **Tratar erros de carregamento:**
   - Adiciona mensagens de erro para arquivos problemáticos sem interromper o processo.

6. **Verificar imagens carregadas:**
   - Lança um erro se nenhuma imagem válida for encontrada.
   ```python
   if not images:
       raise ValueError("Nenhuma imagem válida foi carregada.")
   ```

---

## Mensagens de Log
- **Informativas:**
  - Mostra o número total de imagens carregadas.
  ```
  [INFO] Total de X imagens carregadas com sucesso.
  ```

- **Avisos:**
  - Notifica sobre arquivos não suportados ou inválidos.
  ```
  [AVISO] 'arquivo.txt' não é uma imagem suportada. Ignorando...
  ```

- **Erros:**
  - Relata falhas ao carregar arquivos específicos.
  ```
  [ERRO] Falha ao carregar 'imagem_invalida.png'.
  ```

---

## Exemplo de Uso

```python
folder_path = 'BSDS500-master/BSDS500/data/images/train'

try:
    images = load_images_from_folder(folder_path)
except Exception as e:
    print(f"Ocorreu um erro: {e}")
```

---

## Aplicações
- **Carregamento de Dados para Treinamento:**
  - Ideal para carregar imagens para modelos de aprendizado de máquina.
- **Pré-processamento em Massa:**
  - Pode ser usada como um passo inicial antes de aplicar transformações (normalização, redimensionamento, etc.).

---

## Erros Comuns
1. **Caminho Inválido:**
   - Garantir que o caminho fornecido exista e seja uma pasta válida.

2. **Imagens Não Suportadas:**
   - Certifique-se de que as imagens tenham extensões suportadas.

3. **Nenhuma Imagem Carregada:**
   - Verifique se a pasta contém imagens válidas.

---

## Melhorias Futuras
- **Adição de Normalização Automática:**
  - Normalizar as imagens para o intervalo [0, 1] durante o carregamento.
- **Redimensionamento Opcional:**
  - Adicionar um parâmetro para redimensionar as imagens automaticamente.

---

## Referências
- Documentação OpenCV: [https://docs.opencv.org/](https://docs.opencv.org/)
