# Projeto de Transfer Learning (Cats vs Dogs)

Este repositório contém um **projeto completo de Transfer Learning** em Python (TensorFlow/Keras) para classificar **gatos vs cães**.
Feito para rodar **no Google Colab**, mas também funciona localmente com GPU.

## Objetivo
- Aplicar *Transfer Learning* com uma rede pré-treinada em ImageNet (EfficientNetB0 por padrão).
- Treinar primeiro apenas a *cabeça* (camadas finais adicionadas) e depois **fine-tuning** parcial do backbone.
- Avaliar com métricas (Accuracy, AUC, Matriz de Confusão, ROC) e salvar o melhor modelo.

## Dataset
- Padrão: [`cats_vs_dogs` via TensorFlow Datasets](https://www.tensorflow.org/datasets/catalog/cats_vs_dogs)
- Alternativa (custom): sua própria base com duas pastas por classe (ex.: `data/train/cats`, `data/train/dogs`, etc.).
- O código possui **duas rotas**: TFDS **ou** diretórios locais.

> Observação: o dataset de gatos e cachorros também está disponível pela Microsoft (Azure): https://www.microsoft.com/en-us/download/details.aspx?id=54765

## Como rodar no Colab
1. Abra o notebook: `notebooks/transfer_learning_cats_dogs.ipynb` no Google Colab.
2. **GPU**: *Runtime* → *Change runtime type* → **GPU (T4/A100)**.
3. Execute as células em ordem.
4. (Opcional) Para usar **seu dataset**, siga a seção "Usando dataset próprio" no notebook.

## Estrutura
```
ml-transfer-learning-cats-dogs/
├─ data/                      # vazio (use se optar por dataset próprio)
├─ models/                    # modelos salvos (checpoints)
├─ notebooks/
│  └─ transfer_learning_cats_dogs.ipynb
├─ requirements.txt
├─ .gitignore
└─ README.md
```

## Entregáveis
- Notebook completo, com:
  - **Pipeline TFDS**: split 80/10/10, *data augmentation*, *prefetch/cache*.
  - **Backbone pré-treinado** (EfficientNetB0).
  - **Treino em duas fases** (congelado → *fine-tuning*).
  - **Callbacks**: EarlyStopping, ReduceLROnPlateau, ModelCheckpoint.
  - **Avaliação**: curvas de treino, ROC, matriz de confusão, exemplos preditos.
  - **Export**: salvamento do melhor modelo em `models/best_model.keras`.
- `requirements.txt` para reprodução local.

## Licença
Uso educacional. Dataset e modelos seguem as respectivas licenças.
