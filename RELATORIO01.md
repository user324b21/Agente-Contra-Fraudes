# Relatório técnico completo

## Projeto de detecção de fraude em transações de cartão

| Item | Informação |
|---|---|
| Diretório | `/mnt/projetos/PYTHON/Agente de Proteção Contra Fraudes` |
| Notebook analisado | `teste.ipynb` |
| Nome citado na análise documental | `deteccao_fraudes_cartao.ipynb` |
| Ambiente virtual | `.venv` |
| Python registrado no notebook | 3.12.3 |
| Kernel registrado no notebook | `Python (Detecção de Fraudes)` |
| Identificador do kernel | `deteccao-fraudes` |
| Linguagem | Python |
| Interface | Jupyter Notebook no VS Code |

## Resumo executivo

O projeto implementa um estudo de classificação binária para identificar transações fraudulentas em uma base fortemente desbalanceada. O conjunto é dividido em treino, validação e teste; os modelos são ajustados apenas com treino, comparados na validação e avaliados uma única vez no teste após congelar modelo e threshold.

Os resultados efetivamente armazenados no notebook mostram que o XGBoost foi selecionado pela maior Average Precision na validação, e o threshold `0.961683` foi escolhido pelo maior F1 na validação. No teste, o XGBoost obteve:

| Métrica da classe fraude | Resultado |
|---|---:|
| Precisão | 0.9344 |
| Recall | 0.7703 |
| F1-score | 0.8444 |
| Average Precision | 0.8318 |
| ROC-AUC | 0.9657 |
| Acurácia | 0.9995 |

A matriz de confusão do teste foi `[[42644, 4], [17, 57]]`, isto é:

- 42.644 verdadeiros negativos;
- 4 falsos positivos;
- 17 falsos negativos;
- 57 verdadeiros positivos.

Assim, o modelo sinalizou 61 transações no teste e classificou corretamente 57 das 74 fraudes reais. Esses números são confirmados pelas saídas armazenadas no notebook.

## Diagnóstico inicial dos arquivos encontrados

Arquivos relevantes encontrados no diretório:

- `teste.ipynb`: notebook principal efetivamente localizado;
- `README.md`: descrição geral do projeto;
- `requirements.txt`: dependências com intervalos de versões;
- `analise.txt`: instruções e referências fornecidas para esta auditoria;
- `.venv/`: ambiente virtual local;
- `RELATORIO_TECNICO_COMPLETO.md`: arquivo criado por esta documentação.

Pendência de nomenclatura: o arquivo `deteccao_fraudes_cartao.ipynb` citado no documento de análise e no README não existe no diretório observado. O notebook principal disponível é `teste.ipynb`.

## Objetivos

Os objetivos documentados no projeto são:

1. explorar o desbalanceamento da base;
2. preparar os dados sem vazamento;
3. comparar Regressão Logística, Random Forest e XGBoost;
4. otimizar a Regressão Logística;
5. selecionar o modelo pela Average Precision na validação;
6. selecionar um threshold pela maximização do F1 na validação;
7. estimar o desempenho final no teste;
8. comparar a importância das variáveis e utilizar SHAP.

## Ambiente de desenvolvimento

### Python e ambiente virtual

O notebook registra Python 3.12.3. O `.venv/pyvenv.cfg` confirma que o ambiente virtual foi criado com `/usr/bin/python3.12`.

Versões instaladas no ambiente virtual no momento da inspeção:

| Biblioteca | Versão instalada | Intervalo declarado |
|---|---:|---|
| Python | 3.12.3 | não informado |
| NumPy | 2.5.5 | `>=1.26,<3` |
| pandas | 3.1.2 | `>=2.2,<4` |
| Matplotlib | 3.11.2 | `>=3.8,<4` |
| seaborn | 0.13.2 | `>=0.13,<1` |
| scikit-learn | 1.9.1 | `>=1.4,<2` |
| SHAP | 0.54.1 | `>=0.46,<1` |
| XGBoost | 3.4.1 | `>=2.0,<4` |
| ipykernel | 7.4.0 | `>=6.29,<7` |
| JupyterLab | 4.6.7 | não listado diretamente |

Estas versões podem ter sido diferentes no momento original da execução. O notebook contém saídas armazenadas de uma execução anterior, mas não registra um arquivo de lock ou manifest completo de todas as bibliotecas.

### Kernel Jupyter

O kernel registrado no notebook é `deteccao-fraudes`, exibido como `Python (Detecção de Fraudes)`, com Python 3.12.3.

A existência do kernel foi inferida pelos metadados do notebook e não foi possível confirmar neste relatório se ele continua registrado no ambiente local do Jupyter.

### Interpretador do VS Code

Durante o desenvolvimento, foi relatado que o VS Code chegou a utilizar `/usr/bin/python3`, enquanto o projeto possui `.venv`. Isso não significa que o kernel efetivamente utilizado pelo notebook era `/usr/bin/python3`.

A distinção correta é:

- interpretador do VS Code: usado pelo editor e pelo Pylance;
- kernel Jupyter: usado para executar células;
- ambiente virtual: conjunto de pacotes e executável armazenado em `.venv`.

O notebook não fornece evidência suficiente para afirmar que todos os problemas de associação entre interpretador, Pylance e kernel foram definitivamente resolvidos.

## Dataset

### Origem

URL registrada no notebook:

```text
https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv
```

O carregamento é feito diretamente com pandas:

```python
df = pd.read_csv(DATA_URL)
```

Não há confirmação registrada de que o CSV tenha sido salvo no projeto.

### Estrutura esperada

O código verifica a presença de:

- `Time`;
- `Amount`;
- `Class`;
- componentes `V1` a `V28`, presentes pela natureza da base utilizada.

A coluna `Class` deve conter somente 0 e 1, sem valores ausentes. O código também verifica se há colunas obrigatórias ausentes.

As informações confirmadas de quantidade de registros e de variáveis não aparecem como saída persistida em todas as etapas. A divisão final conhecida é:

| Conjunto | Registros |
|---|---:|
| Treino | 199.364 |
| Validação | 42.721 |
| Teste | 42.722 |
| Total | 284.807 |

Esses tamanhos são registrados no documento de análise fornecido e correspondem a uma divisão 70/15/15 estratificada.

### Desbalanceamento

O README informa aproximadamente 99,8% de transações legítimas e 0,2% de fraudes. Em bases assim desbalanceadas:

- acurácia isolada é pouco informativa;
- um modelo pode ter acurácia alta sem detectar fraudes;
- Precisão, Recall e F1 da classe fraude são mais relevantes;
- Average Precision e curva Precisão-Recall são especialmente úteis;
- métricas derivadas da matriz de confusão precisam ser interpretadas operacionalmente.

O notebook não contém uma saída persistida que permita comprovar a contagem absoluta de fraudes e legítimas neste registro atual, por isso as contagens individuais devem ser tratadas como pendência de verificação independente.

## Preparação e divisão dos dados

O conjunto é separado em:

```python
X = df.drop(columns=["Class"])
y = df["Class"]
```

A primeira divisão usa 30% dos dados para o conjunto temporário:

```python
X_train, X_temp, y_train, y_temp = train_test_split(
    X,
    y,
    test_size=0.30,
    stratify=y,
    random_state=RANDOM_STATE,
)
```

Depois, o conjunto temporário é dividido igualmente:

```python
X_val, X_test, y_val, y_test = train_test_split(
    X_temp,
    y_temp,
    test_size=0.50,
    stratify=y_temp,
    random_state=RANDOM_STATE,
)
```

O valor usado é `RANDOM_STATE = 42`.

### Transformação de Amount

`Amount` recebe `log1p`. Embora o README descreva essa transformação no carregamento/preparação, o registro efetivo das células mostradas indica a manutenção da variável no conjunto de dados e não uma transformação persistida como uma coluna separada de pipeline. Portanto, a aplicação e o momento exato de `log1p` precisam ser confirmados pela execução completa da célula correspondente.

### Escalonamento

`StandardScaler` é utilizado dentro dos pipelines. Isso mantém o ajustamento do escalonador isolado:

- no treino para o modelo baseline;
- nos folds de treino durante a validação cruzada;
- fora do conjunto de teste.

Essa organização reduz vazamento de estatísticas da validação ou do teste para o treinamento.

### Preservação do teste

O teste só é utilizado depois da comparação dos modelos, da otimização e da seleção do threshold. Não participa da definição dos hiperparâmetros, da escolha do modelo nem da definição do limiar.

## Treinamento e comparação dos modelos

Os resultados abaixo são saídas armazenadas do notebook para o threshold aplicado na validação e no experimento de candidatos.

### Regressão Logística

Baseline configurado no projeto:

- pipeline com `StandardScaler`;
- `LogisticRegression`;
- `max_iter=1000`;
- `random_state=42`;
- sem configuração explícita de `class_weight` no baseline.

Limitações observadas:

- pode ser superada por modelos não lineares;
- class_weight de um candidato separado altera o compromisso entre precisão e recall;
- coeficientes precisam ser interpretados na escala dos dados escalados.

### Random Forest

Configuração registrada no baseline:

- `n_estimators=200`;
- `class_weight="balanced"`;
- `n_jobs=-1`;
- `random_state=42`;
- pipeline com `StandardScaler`.

O modelo apresenta boa combinação de precisão e recall no threshold 0.50 da validação.

### XGBoost

Configuração registrada no baseline:

- `n_estimators=250`;
- `max_depth=5`;
- `learning_rate=0.05`;
- `subsample=0.8`;
- `colsample_bytree=0.8`;
- `scale_pos_weight` calculado como negativos/positivos no treino;
- `eval_metric="logloss"`;
- `tree_method="hist"`;
- `n_jobs=-1`;
- `random_state=42`;
- pipeline com `StandardScaler`.

O `scale_pos_weight` é usado para compensar o desbalanceamento. Seu valor exato não aparece em uma saída persistida atual, mas pode ser calculado como:

```python
negative_count / positive_count
```

dentro do conjunto de treino.

## Otimização de hiperparâmetros

O GridSearchCV foi aplicado à Regressão Logística com:

- pipeline contendo `StandardScaler`;
- `LogisticRegression(class_weight="balanced", max_iter=1500, random_state=42)`;
- `StratifiedKFold(n_splits=3, shuffle=True, random_state=42)`;
- grade `model__C` com `[0.1, 1.0, 10.0]`;
- métrica `recall`;
- `refit=True`;
- `n_jobs=-1`.

Resultado armazenado:

- melhor parâmetro: `model__C = 1.0`;
- recall médio na validação cruzada do treino: `0.9244`;
- nove ajustes ao todo: três folds para cada um dos três candidatos.

Esse resultado pertence à validação cruzada feita dentro de `X_train` e `y_train`. Não é o resultado do conjunto de validação separado `X_val/y_val`.

## Seleção do modelo final

A tabela efetivamente armazenada no notebook é:

| Modelo | Precisão | Recall | F1 | Average Precision | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| XGBoost | 0.7468 | 0.7973 | 0.7712 | 0.8205 | 0.9858 |
| Random Forest | 0.8730 | 0.7432 | 0.8029 | 0.8103 | 0.9478 |
| Regressão Logística | 0.7857 | 0.5946 | 0.6769 | 0.6704 | 0.9571 |
| Regressão Logística ajustada | 0.0671 | 0.8784 | 0.1246 | 0.6301 | 0.9684 |

Critério escolhido:

```python
nome_modelo_final = comparacao_validacao["average_precision"].idxmax()
```

Modelo selecionado: XGBoost.

O Random Forest obteve maior F1 no threshold 0.50, mas o experimento definiu Average Precision como critério de seleção. Por isso, não ganhou a seleção, apesar de apresentar métricas fortes no mesmo split.

## Seleção do threshold

Os thresholds comparados na validação foram `0.50`, `0.30` e o threshold obtido pela maximização do F1.

| Threshold | Precisão | Recall | F1 | Sinalizadas | VP | FP | FN |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0.961683 | 0.9310 | 0.7297 | 0.8182 | 58 | 54 | 4 | 20 |
| 0.500000 | 0.7468 | 0.7973 | 0.7712 | 79 | 59 | 20 | 15 |
| 0.300000 | 0.5960 | 0.7973 | 0.6821 | 99 | 59 | 40 | 15 |

O threshold final foi calculado pela curva Precisão-Recall:

```python
precisao_curva_val, recall_curva_val, thresholds_validacao = precision_recall_curve(
    y_val, probabilidades_validacao_finais
)
f1_curva_val = (
    2 * precisao_curva_val[:-1] * recall_curva_val[:-1]
    / (precisao_curva_val[:-1] + recall_curva_val[:-1] + 1e-12)
)
indice_melhor_f1 = int(np.argmax(f1_curva_val))
THRESHOLD = float(thresholds_validacao[indice_melhor_f1])
```

Resultado: `THRESHOLD = 0.961683`.

O threshold foi escolhido exclusivamente na validação. Ele não foi ajustado com o teste.

Comparativamente:

- o threshold otimizado manteve mais precisão e menos falsos positivos;
- o threshold 0.50 sinalizou mais transações e encontrou mais fraudes na validação;
- o threshold 0.30 reduziu a precisão e aumentou o número de falsos positivos;
- em ambos os thresholds fixos, o recall permaneceu igual a 0.7973 na validação.

## Avaliação final no teste

O modelo final foi o XGBoost e o threshold foi congelado em `0.961683`.

### Métricas

| Métrica | Resultado |
|---|---:|
| Precisão da fraude | 0.9344 |
| Recall da fraude | 0.7703 |
| F1 da fraude | 0.8444 |
| Average Precision | 0.8318 |
| ROC-AUC | 0.9657 |
| Acurácia | 0.9995 |
| Transações sinalizadas | 61 |
| Verdadeiros positivos | 57 |
| Falsos positivos | 4 |
| Falsos negativos | 17 |

### Matriz de confusão

```text
[[42644     4]
 [   17    57]]
```

- verdadeiro negativo: transação legítima corretamente aceita;
- falso positivo: transação legítima incorretamente sinalizada;
- falso negativo: fraude não detectada;
- verdadeiro positivo: fraude corretamente detectada.

No teste, o recall significa que 57 de 74 fraudes foram detectadas. A precisão significa que 57 das 61 decisões positivas estavam corretas.

### Discrepâncias entre documentos

O README contém outros valores obtidos em um split diferente ou em outra execução:

- baseline de teste no threshold 0.50;
- busca com recall médio `0.8984`;
- limiares 0.50 e 0.30;
- transações sinalizadas diferentes.

Esses valores não devem ser combinados com a execução atual do notebook sem confirmar que os splits e o código são idênticos. Neste relatório, prevalecem os números armazenados nas saídas mais recentes do notebook.

## Importância das variáveis

A comparação usa:

- magnitude absoluta e sinal dos coeficientes da Regressão Logística ajustada;
- `feature_importances_` do Random Forest;
- `feature_importances_` do XGBoost.

As 15 variáveis mais importantes, ordenadas pela importância nativa do XGBoost na saída armazenada, foram:

| Variável | Coeficiente logístico | Magnitude | Random Forest | XGBoost |
|---|---:|---:|---:|---:|
| V14 | -1.3904 | 1.3904 | 0.1842 | 0.4527 |
| V10 | -1.8074 | 1.8074 | 0.1152 | 0.0700 |
| V4 | 1.6391 | 1.6391 | 0.1177 | 0.0650 |
| V12 | -1.1871 | 1.1871 | 0.0999 | 0.0297 |
| Amount | 1.4749 | 1.4749 | 0.0091 | 0.0272 |
| V8 | -0.6809 | 0.6809 | 0.0080 | 0.0237 |
| V21 | 0.2917 | 0.2917 | 0.0208 | 0.0232 |
| V20 | -0.8261 | 0.8261 | 0.0098 | 0.0223 |
| V13 | -0.4483 | 0.4483 | 0.0071 | 0.0217 |
| V3 | 0.2551 | 0.2551 | 0.0623 | 0.0193 |
| V26 | -0.0423 | 0.0423 | 0.0073 | 0.0180 |
| V11 | 0.4970 | 0.4970 | 0.0473 | 0.0169 |
| V23 | 0.1117 | 0.1117 | 0.0052 | 0.0163 |
| V17 | -0.9158 | 0.9158 | 0.0972 | 0.0155 |
| V19 | 0.3087 | 0.3087 | 0.0104 | 0.0153 |

### Limitação da interpretação

`V1` a `V28` são componentes PCA. Seus nomes não representam diretamente atributos de negócio como local, comerciante ou tipo de compra. As importâncias podem indicar quais componentes contribuem para as previsões, mas não revelam significado operacional original nem relações causais.

## Explicabilidade SHAP

### Configuração global

O SHAP foi configurado com:

- background amostrado exclusivamente de `X_train`;
- até 500 observações no background;
- máximo efetivo armazenado na saída de 100 observações devido ao `max_samples=100`;
- até 300 observações de `X_val` na explicação global;
- `LinearExplainer` para Regressão Logística;
- `TreeExplainer` para os modelos de árvore;
- perturbação interventional;
- saída bruta dos modelos de árvore;
- gráfico global de barras.

A saída armazenada registra explicitamente que o SHAP utilizou 100 observações do background, embora o código permita o uso de até 500.

### Escalas SHAP

Para modelos de árvore, o SHAP usa a saída bruta do modelo. Para Regressão Logística, usa a escala linear de log-odds.

O gráfico global permite comparar quais variáveis tiveram maior contribuição média na amostra utilizada, mas não significa causalidade.

### Explicação local

Depois da avaliação no teste, o código selecionou uma transação sinalizada:

- índice da transação: `42756`;
- classe real: `1`, ou seja, fraude;
- probabilidade prevista: `0.9999`;
- threshold: `0.961683`;
- decisão: fraude sinalizada.

Foi gerado um gráfico Waterfall para essa observação. Nenhum valor individual SHAP das features está registrado neste relatório porque não foi confirmado em texto estruturado; os gráficos armazenados existem no notebook.

## Histórico de erros, dificuldades e soluções

### Erro 1 — NameError: train_test_split

- tipo: erro de programação/importação;
- causa: `train_test_split` foi usado sem importação no kernel;
- solução aplicada:

```python
from sklearn.model_selection import train_test_split
```

- situação: resolvido no notebook atual.

### Erro 2 — NameError: Pipeline

- tipo: erro de programação/importação;
- causa: `Pipeline` não estava disponível no ambiente de execução da célula;
- solução aplicada:

```python
from sklearn.pipeline import Pipeline
```

- situação: resolvido no notebook atual.

### Erro 3 — NameError: roc_curve e precision_recall_curve

- tipo: erro de programação/importação;
- causa: funções usadas sem serem importadas;
- solução aplicada:

```python
from sklearn.metrics import roc_curve, precision_recall_curve
```

- situação: resolvido no notebook atual.

### Erro 4 — NameError: StratifiedKFold e GridSearchCV

- tipo: erro de programação/importação;
- causa: classes de validação cruzada usadas antes da importação;
- solução aplicada:

```python
from sklearn.model_selection import StratifiedKFold, GridSearchCV
```

- situação: resolvido no notebook atual.

### Erro 5 — NameError: confusion_matrix

- tipo: erro de programação/importação;
- causa: função usada na seleção de threshold sem importação;
- solução aplicada:

```python
from sklearn.metrics import confusion_matrix
```

- situação: resolvido no notebook atual.

### Erro 6 — Problemas de interpretação do kernel e do interpretador no VS Code

- tipos: integração de ambiente e configuração;
- sintomas relatados:
  - VS Code utilizando `/usr/bin/python3`;
  - ambiente virtual `.venv`;
  - kernel `deteccao-fraudes`;
  - Pylance indicando imports ausentes;
  - kernel executando enquanto o editor exibia diagnósticos de importação.
- solução esperada:
  - selecionar o interpretador `.venv/bin/python`;
  - selecionar o kernel `Python (Detecção de Fraudes)`;
  - reiniciar o kernel e o Pylance, se necessário.
- situação: não confirmado definitivamente como completamente resolvido por esta auditoria.

### Erro 7 — Sintaxe ao colar código

Foi relatado que uma instrução de importação foi concatenada diretamente à declaração `tuned_pipeline`, sem quebra de linha adequada.

Causa:

- formatação incorreta durante a colagem do código.

Dificuldade:

- o Python exige separação clara entre instruções.

Situação: registrado como dificuldade resolvida por organização das células e quebras de linha.

### Erro 8 — Caracter especial no terminal

Foi relatado problema ao executar uma instrução Python contendo `!` diretamente em um shell.

Explicação:

- `!comando` é uma sintaxe de Jupyter/IPython;
- a mesma expressão não deve ser usada como linguagem Python comum no terminal;
- em uma célula Jupyter, comandos mágicos podem ser válidos;
- no terminal, deve-se usar diretamente o executável do ambiente:

```bash
.venv/bin/python -m pip install -r requirements.txt
```

Situação: não confirmado como erro remanescente no notebook.

### Registro de erros nas saídas atuais

Nenhuma saída armazenada do tipo `error` foi encontrada no notebook atual. Portanto:

- não há mensagem de erro remanescente confirmada nas saídas;
- os NameErrors acima são registrados a partir do histórico fornecido;
- não é possível afirmar que o notebook nunca apresentou outros erros;
- não foram encontrados novos tipos de erro além dos já descritos na análise.

## Registro de aprendizagem

O desenvolvimento exigiu compreender diferenças entre ambiente de execução, kernel e interpretador. Isso mostrou que o editor pode funcionar com um interpretador diferente daquele usado pelo Jupyter.

Outro aprendizado foi a organização das importações. Importar funções no momento em que são utilizadas evita `NameError`, mas a importação compartilhada no início da seção pode melhorar a legibilidade e a reprodutibilidade.

O projeto também exigiu distinguir:

- Acurácia e desempenho da classe minoritária;
- validação cruzada dentro do treino e validação separada;
- threshold fixo e threshold escolhido;
- teste usado para decisão e teste usado apenas para avaliação;
- coeficientes/importâncias e explicações causais;
- componentes PCA e atributos originais.

Essas dificuldades fazem parte da depuração e do processo de aprendizado. Não são evidência de erro metodológico por si só e devem ser tratadas como etapas normais de desenvolvimento.

## Análise crítica

### O que foi implementado corretamente

- separação estratificada entre treino, validação e teste;
- uso de `RANDOM_STATE=42`;
- escalonamento dentro de pipelines;
- uso de validação cruzada estratificada;
- comparação com métricas adequadas ao desbalanceamento;
- preservação do teste até a avaliação final;
- seleção do threshold na validação;
- tratamento da classe minoritária por `class_weight` ou `scale_pos_weight`;
- utilização de explicações SHAP;
- registro das limitações das componentes PCA.

### Boas práticas observadas

- não usar o teste para seleção de hiperparâmetros;
- não usar o teste para selecionar o modelo;
- não usar o teste para ajustar o threshold;
- manter o scaler dentro do pipeline;
- usar múltiplas métricas;
- separar explicação global e local;
- registrar a matriz de confusão e os componentes operacionais.

### Limitações metodológicas

- não há evidência de split temporal por `Time`;
- não há custo monetário explícito associado a falsos positivos e falsos negativos;
- o threshold escolhido é definido pelo F1, não por uma análise de custo operacional;
- a seleção de modelo usa apenas a validação e uma métrica única;
- a base possui componentes PCA, limitando interpretação de negócio;
- a calibração das probabilidades não foi documentada;
- não há teste estatístico ou bootstrap para intervalos de confiança;
- não há validação fora da amostra além do único split fornecido;
- não há monitoramento de deriva para uso futuro.

### Riscos de vazamento

O projeto reduz vazamento por manter o scaler dentro do pipeline e preservar o teste. Pontos que ainda exigem revisão:

- aplicação efetiva de `log1p` em `Amount`;
- uso de todas as variáveis sem validação temporal;
- reamostragem futura deve ocorrer somente nos folds de treino;
- nenhuma probabilidade do teste deve ser usada para ajustar threshold;
- análise SHAP posterior não deve alterar modelo ou threshold.

## Aplicação real

Para aproximar o projeto de uma aplicação real, seriam necessários:

1. separação temporal das transações;
2. definição formal dos custos de falso positivo e falso negativo;
3. calibração das probabilidades;
4. validação cruzada temporal;
5. comparação com regras de baseline operacional;
6. análise de intervalos de confiança;
7. monitoramento de deriva;
8. testes de robustez e estabilidade;
9. auditoria de dados e privacidade;
10. integração com limites de bloqueio e revisão humana;
11. explicações compatíveis com as políticas da organização;
12. análise de qualidade dos dados originais antes da transformação PCA.

## Próximos passos

- confirmar a quantidade absoluta de fraudes e legítimas em uma execução reproduzível;
- verificar a aplicação efetiva de `log1p` em `Amount`;
- avaliar undersampling e oversampling somente dentro dos folds de treino;
- testar Random Forest e XGBoost com grids adicionais;
- comparar thresholds por custo operacional;
- implementar validação temporal;
- verificar calibração das probabilidades;
- executar bootstrap para intervalos de confiança;
- confirmar os resultados em mais de um split;
- registrar versões exatas em um arquivo de lock ou exportação de ambiente;
- disponibilizar uma versão não ambígua de `requirements.txt` ou exportação consolidada;
- esclarecer a diferença entre os resultados do notebook atual e os valores do README.

## Limitações da documentação

Não foi possível verificar durante esta auditoria:

- o número absoluto de linhas e colunas a partir de uma execução atual do notebook;
- a contagem atual de valores ausentes;
- a aplicação efetiva de `log1p`;
- o resultado do `scale_pos_weight`;
- o kernel efetivamente usado em todas as execuções;
- a resolução definitiva dos diagnósticos Pylance;
- se o README representa exatamente o mesmo split usado no notebook atual;
- se todas as mensagens históricas de erro foram preservadas.

Esses itens permanecem pendências de verificação.

## Conclusão

O projeto possui uma estrutura metodológica adequada ao problema de fraude: separa dados, evita vazamento do scaler, usa validação cruzada, compara candidatos e reserva o teste para avaliação final. O XGBoost foi selecionado pela maior Average Precision na validação e obteve precisão `0.9344`, recall `0.7703` e F1 `0.8444` no teste com threshold `0.961683`.

O teste mostrou que o modelo detectou 57 fraudes, deixou de detectar 17 e produziu 4 falsos positivos. A acurácia elevada não deve ser interpretada isoladamente, pois a classe legítima domina a base.

A principal avaliação operacional não é apenas melhorar uma métrica isolada, mas definir o custo relativo de bloqueios indevidos e fraudes não detectadas.

## Glossário técnico

| Termo | Definição |
|---|---|
| Average Precision | área da curva Precisão-Recall, usada em problemas desbalanceados |
| Acurácia | proporção total de acertos |
| Class_weight | peso diferente atribuído às classes pelo modelo |
| False Negative, FN | fraude real não detectada |
| False Positive, FP | transação legítima sinalizada como fraude |
| F1-score | média harmônica entre precisão e recall |
| GridSearchCV | busca de hiperparâmetros com validação cruzada |
| Pipeline | encadeia pré-processamento e modelo |
| Precision | proporção de alertas que são fraudes |
| Recall | proporção de fraudes identificadas |
| ROC-AUC | capacidade de ordenação das probabilidades |
| SHAP | explicações locais e globais por contribuições das variáveis |
| StratifiedKFold | validação cruzada preservando a proporção das classes |
| Threshold | ponto de corte usado para transformar probabilidade em classe |
| True Negative, TN | transação legítima corretamente aceita |
| True Positive, TP | fraude corretamente detectada |

## Verificação final

### Arquivos analisados

- `analise.txt`;
- `teste.ipynb`;
- `README.md`;
- `requirements.txt`;
- `.venv/pyvenv.cfg`.

### Arquivos criados

- `RELATORIO_TECNICO_COMPLETO.md`.

### Integridade do notebook

O notebook não foi executado durante esta auditoria documental. Nenhuma célula foi apagada, corrigida ou executada automaticamente. O relatório não altera o código-fonte do notebook.

### Bibliotecas

Nenhuma biblioteca foi instalada ou atualizada durante esta documentação.

### Informações pendentes

- confirmar a estrutura completa da base com uma leitura controlada;
- confirmar o volume absoluto de fraudes e legítimas;
- confirmar a aplicação de `log1p` em `Amount`;
- confirmar que o kernel registrado continua ativo no ambiente atual;
- resolver definitivamente o contraste entre interpretador Pylance e kernel;
- reconciliar os números do README com a execução armazenada no notebook;
- confirmar eventuais valores SHAP individuais não estruturados nos outputs;
- confirmar se existe um arquivo de lock ou exportação exata do ambiente.
