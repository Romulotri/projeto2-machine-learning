# Previsão de Churn em E-commerce

## 1. Visão geral

Este projeto utiliza técnicas de análise exploratória de dados e Machine Learning para identificar clientes de um e-commerce com maior probabilidade de abandonar a plataforma (*churn*).

A proposta de negócio é apoiar a equipe de retenção na identificação de clientes que podem receber ações preventivas, como cupons e campanhas de relacionamento. A variável-alvo é `Churn`:

- `0`: cliente não abandonou a plataforma;
- `1`: cliente abandonou a plataforma.

## 2. Base de dados

Foi utilizada a base **E-Commerce Churn**, indicada no enunciado do Projeto Avaliativo.

- Arquivo: `E Commerce Dataset.xlsx - E Comm.csv`
- Formato: CSV
- Registros: 5.630
- Colunas originais: 20
- Variável-alvo: `Churn`
- Link disponibilizado no enunciado: [Google Drive – base E-commerce Churn](https://drive.google.com/file/d/1Gcdv7zg4BDquToRBdRwIDksHicJPO0dd/view?usp=sharing)

O dicionário das colunas está em [`dicionario_dados.md`](dicionario_dados.md). As descrições são interpretações operacionais dos nomes das variáveis e da estrutura observada. Quando a unidade ou definição de negócio não está explícita no arquivo, ela deve ser confirmada na documentação original da base.

## 3. Resumo executivo

A base possui 5.630 registros. A variável `Churn` está desbalanceada: 16,84% dos clientes abandonaram a plataforma e 83,16% permaneceram.

Na análise exploratória, observei que:

- `Tenure` apresentou correlação negativa com `Churn` (-0,35), indicando associação entre maior tempo de relacionamento e menor ocorrência de abandono;
- `Complain` apresentou correlação positiva com `Churn` (0,25), indicando associação entre reclamações e abandono;
- `CouponUsed` e `OrderCount` apresentaram correlação positiva de 0,75;
- a distribuição de `CashbackAmount` concentrou-se principalmente entre aproximadamente 130 e 200, com assimetria à direita.

Foram comparados KNN e Árvore de Decisão. Optei pela **Árvore de Decisão com profundidade máxima 7** como recomendação principal, pois apresentou melhor equilíbrio entre precisão, recall, F1-score e diferença entre treino e teste. O KNN identificou mais clientes com churn, mas também gerou mais falsos positivos.

## 4. Metodologia

O desenvolvimento foi organizado nas seguintes etapas:

### 4.1 Análise exploratória (EDA)

- Conferência das dimensões, tipos de dados e estatísticas descritivas;
- Gráfico de distribuição de `Churn`;
- Histograma de `CashbackAmount`;
- Mapa de calor de correlação de Pearson;
- Interpretação dos padrões observados.

### 4.2 Tratamento dos dados

- Não foram encontradas linhas duplicadas;
- Foram identificados valores ausentes em sete colunas;
- No preparo para modelagem, calculei as estatísticas de imputação somente no conjunto de treino e apliquei os mesmos valores ao conjunto de teste;
- Optei pela mediana em `Tenure`, `WarehouseToHome`, `OrderAmountHikeFromlastYear`, `CouponUsed`, `OrderCount` e `DaySinceLastOrder`;
- Optei pela média em `HourSpendOnApp`, cuja assimetria observada foi próxima de zero;
- Para `WarehouseToHome`, apliquei *clipping* no limite superior calculado com o conjunto de treino (36,5). O limite foi aplicado também ao teste;
- Mantive os demais valores identificados como outliers por poderem representar comportamentos legítimos dos clientes.

### 4.3 Engenharia de atributos

Criei a variável `cashback_por_pedido`:

```text
cashback_por_pedido = CashbackAmount / OrderCount
```

A conferência mostrou que não havia pedidos com quantidade zero e que a variável calculada não apresentou valores ausentes ou infinitos.

### 4.4 Separação e preparação para os modelos

- Separei `CustomerID` (identificador) e `Churn` (alvo) das variáveis preditoras;
- Dividi os dados em treino (80%) e teste (20%), com `stratify=y` e `random_state=42`;
- Os conjuntos ficaram com 4.504 registros de treino e 1.126 de teste;
- Apliquei One-Hot Encoding às variáveis categóricas, alinhando as colunas entre treino e teste;
- Apliquei Random Under Sampling somente ao treino: de 3.746 registros da classe 0 e 758 da classe 1, o treino balanceado passou a ter 758 registros de cada classe (1.516 no total);
- Para o KNN, apliquei `StandardScaler` às variáveis numéricas: `fit_transform` no treino balanceado e `transform` no teste;
- Para a Árvore de Decisão, utilizei os dados sem escalonamento.

### 4.5 Modelagem e validação

Foram avaliadas as seguintes configurações:

- KNN: `n_neighbors` = 3, 5, 7 e 9;
- Árvore de Decisão: `max_depth` = 3, 5, 7 e `None`.

Os modelos foram treinados com o conjunto de treino balanceado pelo Random Under Sampling. Para comparar treino e teste de forma consistente, as métricas de ambos foram calculadas sobre suas respectivas distribuições originais, sem reamostragem. No KNN, o conjunto de treino original foi transformado com o mesmo `StandardScaler` ajustado exclusivamente no treino balanceado; o teste recebeu apenas `transform`.

A seleção das configurações foi feita com base nas métricas de teste exigidas na atividade e na diferença entre os resultados de treino e teste. Como não foi separado um terceiro conjunto de validação, os resultados de teste devem ser interpretados como avaliação comparativa dentro deste projeto, e uma aplicação real deveria confirmar a escolha com validação adicional ou dados de um período posterior.

## 5. Resultados

### 5.1 Otimização do KNN

As métricas de treino e teste abaixo foram calculadas nas distribuições originais, sem balanceamento durante a avaliação.

| K | Acurácia treino | Acurácia teste | Precisão treino | Precisão teste | Recall treino | Recall teste | F1 treino | F1 teste | Diferença acurácia |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 3 | 0,805 | 0,749 | 0,463 | 0,390 | 0,982 | 0,868 | 0,629 | 0,538 | 0,056 |
| 5 | 0,799 | 0,767 | 0,452 | 0,411 | 0,921 | 0,879 | 0,606 | 0,560 | 0,031 |
| 7 | 0,794 | 0,758 | 0,445 | 0,396 | 0,906 | 0,826 | 0,597 | 0,536 | 0,036 |
| 9 | 0,784 | 0,763 | 0,430 | 0,401 | 0,873 | 0,816 | 0,576 | 0,537 | 0,021 |

Optei por K = 5 como configuração de referência do KNN, pois apresentou o melhor F1-score no teste (0,560), a maior acurácia de teste (0,767) e diferenças de desempenho moderadas entre treino e teste. K = 9 teve a menor diferença de acurácia, mas desempenho de teste inferior ao K = 5 nas métricas principais.

### 5.2 Otimização da Árvore de Decisão

| Profundidade | Acurácia treino | Acurácia teste | Precisão treino | Precisão teste | Recall treino | Recall teste | F1 treino | F1 teste | Diferença acurácia |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 3 | 0,715 | 0,710 | 0,359 | 0,355 | 0,883 | 0,879 | 0,511 | 0,505 | 0,006 |
| 5 | 0,783 | 0,756 | 0,429 | 0,396 | 0,879 | 0,853 | 0,576 | 0,541 | 0,027 |
| 7 | 0,859 | 0,845 | 0,551 | 0,525 | 0,861 | 0,821 | 0,672 | 0,641 | 0,014 |
| Sem limite (`None`) | 0,877 | 0,840 | 0,578 | 0,514 | 1,000 | 0,942 | 0,732 | 0,665 | 0,037 |

Optei pela profundidade 7 como configuração de referência da Árvore de Decisão, pois apresentou a maior acurácia de teste (0,845), o melhor F1-score entre as configurações limitadas (0,641) e a menor diferença de acurácia entre as configurações de maior complexidade (0,014). A árvore sem limite teve recall e F1-score de teste maiores, mas também apresentou diferenças mais elevadas entre treino e teste, especialmente no F1-score.

### 5.3 Diagnóstico de overfitting e comparação dos modelos

No KNN, K = 3 apresentou as maiores diferenças entre treino e teste (0,056 na acurácia e 0,091 no F1-score), enquanto K = 9 apresentou as menores diferenças (0,021 e 0,039). K = 5 foi selecionado pelo melhor desempenho geral no teste, sem apresentar o maior intervalo entre os conjuntos.

Na Árvore de Decisão, a profundidade 3 apresentou diferenças muito pequenas, mas desempenho inferior, sugerindo possível subajuste. A árvore sem limite apresentou a maior diferença de acurácia da família (0,037) e diferença de F1-score de 0,067, indicando maior sinal de sobreajuste. A profundidade 7 apresentou o melhor equilíbrio, com diferença de acurácia de 0,014 e diferença de F1-score de 0,031.

| Modelo selecionado | Acurácia treino | Acurácia teste | Precisão teste | Recall teste | F1-score teste | Diferença acurácia |
|---|---:|---:|---:|---:|---:|---:|
| KNN (K=5) | 0,799 | 0,767 | 0,411 | 0,879 | 0,560 | 0,031 |
| Árvore (profundidade 7) | 0,859 | 0,845 | 0,525 | 0,821 | 0,641 | 0,014 |

### 5.4 Matrizes de confusão

A ordem das linhas e colunas é: classe real/predita `0` (não abandonou) e `1` (abandonou).

**KNN (K=5)**

| | Predito: não abandonou | Predito: abandonou |
|---|---:|---:|
| Real: não abandonou | 697 | 239 |
| Real: abandonou | 23 | 167 |

**Árvore de Decisão (profundidade 7)**

| | Predito: não abandonou | Predito: abandonou |
|---|---:|---:|
| Real: não abandonou | 795 | 141 |
| Real: abandonou | 34 | 156 |

### 5.5 Interpretação para o negócio

O KNN identificou corretamente 167 dos 190 clientes que abandonaram, deixando passar 23 (falsos negativos). Entretanto, classificou 239 clientes que permaneceram como se fossem abandonar (falsos positivos).

A Árvore de Decisão identificou corretamente 156 clientes que abandonaram, deixando passar 34 (falsos negativos). Em contrapartida, apresentou 141 falsos positivos.

O falso positivo pode gerar um cupom ou ação de retenção desnecessária. O falso negativo representa uma oportunidade de retenção não identificada e pode resultar na perda de receita futura. Como a base não contém valores de margem, custo dos cupons ou valor do cliente ao longo do tempo, não é possível quantificar financeiramente cada tipo de erro.

Como análise de sensibilidade, sejam `C_FP` o custo de um cupom concedido desnecessariamente e `C_FN` o custo estimado de perder a oportunidade de reter um cliente. Com os resultados observados, o custo agregado simplificado do KNN seria `239 × C_FP + 23 × C_FN`, enquanto o da Árvore seria `141 × C_FP + 34 × C_FN`. Sob essas hipóteses, o KNN teria menor custo agregado se `C_FN / C_FP` fosse superior a `98 / 11`, aproximadamente 8,91. Esse limite não é uma estimativa dos custos reais: é uma comparação condicional que depende de a empresa medir esses valores e assumir que cada erro tem custo médio constante.

### 5.6 Veredito

Optei pela **Árvore de Decisão com profundidade 7** como modelo recomendado para a aplicação analisada. Ela apresentou maior acurácia de teste (84,5%), maior precisão para a classe `Churn` (52,5%), maior F1-score (0,641) e menor diferença entre acurácia de treino e teste (0,014) em comparação com o KNN selecionado.

O KNN apresentou recall superior (87,9% contra 82,1%), sendo uma alternativa quando a prioridade operacional for identificar o maior número possível de clientes em risco, mesmo com mais falsos positivos. Antes de colocar qualquer modelo em produção, seria necessário validar os custos reais dos cupons e da perda de clientes e acompanhar o desempenho com dados novos.

## 6. Como executar

1. Instale Python 3.12.
2. Abra a pasta do projeto no Visual Studio Code.
3. Crie e ative um ambiente virtual.
4. Instale as bibliotecas utilizadas:

```bash
python -m pip install numpy pandas matplotlib seaborn scikit-learn imbalanced-learn jupyter ipykernel
```

5. Coloque o CSV na pasta `dados/`.
6. Abra `projeto_machine_learning.ipynb` no VSCode e selecione o kernel do ambiente virtual do projeto.
7. Execute as células do notebook na ordem apresentada.

Estrutura sugerida:

```text
projeto2-machine-learning/
├── dados/
│   └── E Commerce Dataset.xlsx - E Comm.csv
├── .venv/
├── projeto_machine_learning.ipynb
├── README.md
└── dicionario_dados.md
```

## 7. Tecnologias utilizadas

- Python 3.12
- Pandas e NumPy
- Matplotlib e Seaborn
- Scikit-learn
- Imbalanced-learn
- Jupyter Notebook

## 8. Limitações e próximos passos

- Confirmar as definições e unidades oficiais de cada variável na documentação original da base;
- Avaliar os custos financeiros reais de falsos positivos e falsos negativos;
- Validar o modelo em dados de um período posterior e monitorar mudanças no comportamento dos clientes;
- Avaliar o resultado de campanhas de retenção por meio de teste controlado antes de automatizar a oferta de cupons.
