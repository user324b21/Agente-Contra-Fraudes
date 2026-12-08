# Detecção de fraude em transações de cartão

Projeto didático para identificar fraudes em uma base de transações com classes muito desbalanceadas. Como aproximadamente 99,8% das transações são normais, acurácia isolada não mede a utilidade do modelo: um classificador que sempre prevê a classe normal pode parecer preciso e não encontrar fraude alguma. O notebook prioriza precisão, recall e F1 da classe `1`, além das curvas ROC e precisão-recall.

## Preparação

O notebook lê o CSV diretamente da URL pública usada no projeto:

`https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv`

O arquivo não é salvo no repositório. `Amount` recebe a transformação `log1p`; `Time` e as variáveis `V1` a `V28` são mantidas. Os dados são divididos com `stratify` antes do escalonamento, e o `StandardScaler` é ajustado dentro de cada `Pipeline` para evitar vazamento entre treino e teste.

## Modelos e avaliação

O notebook compara regressão logística, Random Forest com `class_weight="balanced"` e XGBoost com `scale_pos_weight`. Os baselines são comparados na validação com threshold `0.50`; a seleção do modelo e do limiar também usa somente a validação. O conjunto de teste fica reservado para a avaliação final.

Resultados dos baselines na validação, com threshold `0.50`:

| Modelo | Precisão fraude | Recall fraude | F1 fraude | Average precision | ROC AUC |
|---|---:|---:|---:|---:|---:|
| Regressão logística | 0.8036 | 0.6081 | 0.6923 | 0.6705 | 0.9560 |
| Random Forest | 0.8730 | 0.7432 | 0.8029 | 0.8103 | 0.9478 |
| XGBoost | 0.7468 | 0.7973 | 0.7712 | 0.8205 | 0.9858 |

O `GridSearchCV` ajusta `C` da regressão logística balanceada entre `0.1`, `1.0` e `10.0`, usando validação cruzada estratificada de três folds e `recall` como critério. A busca selecionou `C=0.1`, com recall médio de `0.9215` nos folds de treino. A comparação geral selecionou o XGBoost pela maior Average Precision na validação (`0.8205`); são critérios distintos para etapas distintas.

### Experimento de threshold na validação

| Threshold | Precisão | Recall | F1 | Alertas | Falsos positivos | Falsos negativos |
|---:|---:|---:|---:|---:|---:|---:|
| 0.50 | 0.7468 | 0.7973 | 0.7712 | 79 | 20 | 15 |
| 0.30 | 0.5960 | 0.7973 | 0.6821 | 99 | 40 | 15 |
| 0.961683 (selecionado por F1) | 0.9310 | 0.7297 | 0.8182 | 58 | 4 | 20 |

Neste split, baixar o limiar de `0.50` para `0.30` aumentou os alertas e os falsos positivos, mas não elevou o recall. O limiar final foi escolhido por maximizar o F1 na validação, não por ser universalmente melhor.

### Avaliação final no teste

O XGBoost, com threshold `0.961683` escolhido na validação, obteve precisão de fraude `0.9344`, recall `0.7703`, F1 `0.8444`, Average Precision `0.8318`, ROC AUC `0.9657` e acurácia `0.9995`. A matriz de confusão foi `[[42644, 4], [17, 57]]`: 57 fraudes detectadas, 4 falsos positivos e 17 fraudes não detectadas.

## Explicabilidade

O gráfico SHAP global destaca `V4` como a variável individual com maior média de valor SHAP absoluto entre as exibidas; depois aparecem `V14` e `V12`. Na explicação local de uma fraude do teste (índice `42756`), as maiores contribuições em direção à classificação como fraude foram `V14`, `V4`, `V12` e `V10`. Essas variáveis são componentes PCA: os resultados explicam o comportamento do modelo, mas não revelam atributos originais diretamente interpretáveis. O notebook também mostra importâncias nativas dos modelos e coeficientes da regressão logística.

## Como executar

No Linux, selecione o kernel `Python (Detecção de Fraudes)` no VS Code e instale as dependências no ambiente virtual do projeto:

```bash
.venv/bin/python -m pip install -r requirements.txt
```

Abra `Agente_proteção_contra_falhas.ipynb` e execute as células em ordem. A primeira leitura baixa os dados diretamente para a sessão; não adicione o CSV ao repositório.

## Diferenças em relação à abordagem de referência

Além da exploração inicial, o projeto inclui um baseline de regressão logística, compara Random Forest e XGBoost, mede average precision e ROC AUC, e busca hiperparâmetros com validação cruzada estratificada orientada a recall. Também mantém o escalonamento dentro de pipelines para evitar vazamento, compara o limiar `0.50` com `0.30` e inclui explicações locais e globais com SHAP.

## Limites e próximos passos

A busca prioriza recall, mas a escolha operacional deve ponderar precisão e custos reais de investigação. Oversampling/undersampling e atributos de sequência temporal ficam como extensões; qualquer reamostragem deve ocorrer apenas dentro dos folds de treino.

> Este notebook é um estudo educacional, não um sistema de decisão financeira pronto para produção.
