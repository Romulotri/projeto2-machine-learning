# Dicionário de dados — E-Commerce Churn

Este dicionário descreve as colunas identificadas no arquivo `E Commerce Dataset.xlsx - E Comm.csv` e a variável de engenharia criada no projeto.

**Nota sobre as definições:** as descrições abaixo são interpretações operacionais baseadas nos nomes das colunas, nos valores observados e no contexto de e-commerce. A unidade exata e o significado oficial de algumas variáveis devem ser confirmados na documentação original da base antes da publicação definitiva.

| Coluna | Tipo observado | Descrição operacional | Uso no projeto |
|---|---|---|---|
| `CustomerID` | Inteiro | Identificador do cliente. | Excluída das variáveis preditoras por ser identificador. |
| `Churn` | Inteiro | Indica se o cliente abandonou a plataforma: 0 = não; 1 = sim. | Variável-alvo (`y`). |
| `Tenure` | Decimal | Tempo de relacionamento do cliente com a plataforma; a unidade deve ser confirmada na documentação da base. | Variável preditora; nulos preenchidos pela mediana do treino. |
| `PreferredLoginDevice` | Texto | Dispositivo preferido para acessar a plataforma. | Variável categórica submetida a One-Hot Encoding. |
| `CityTier` | Inteiro | Categoria ou nível da cidade do cliente (valores observados: 1 a 3). | Variável preditora. |
| `WarehouseToHome` | Decimal | Distância entre o armazém e a residência do cliente; a unidade deve ser confirmada na documentação da base. | Variável preditora; nulos preenchidos pela mediana do treino e limite superior tratado por clipping. |
| `PreferredPaymentMode` | Texto | Forma de pagamento preferida pelo cliente. | Variável categórica submetida a One-Hot Encoding. |
| `Gender` | Texto | Categoria de gênero registrada na base. | Variável categórica submetida a One-Hot Encoding. |
| `HourSpendOnApp` | Decimal | Tempo de uso do aplicativo, aparentemente medido em horas; confirmar a definição oficial. | Variável preditora; nulos preenchidos pela média do treino. |
| `NumberOfDeviceRegistered` | Inteiro | Quantidade de dispositivos registrados pelo cliente. | Variável preditora. |
| `PreferedOrderCat` | Texto | Categoria de produto preferida pelo cliente. O nome foi mantido como aparece no arquivo original. | Variável categórica submetida a One-Hot Encoding. |
| `SatisfactionScore` | Inteiro | Pontuação de satisfação do cliente (valores observados: 1 a 5). | Variável preditora. |
| `MaritalStatus` | Texto | Estado civil registrado na base. | Variável categórica submetida a One-Hot Encoding. |
| `NumberOfAddress` | Inteiro | Quantidade de endereços associados ao cliente. | Variável preditora. |
| `Complain` | Inteiro | Indicador de reclamação (0 ou 1). | Variável preditora. |
| `OrderAmountHikeFromlastYear` | Decimal | Medida de aumento do valor dos pedidos em relação ao ano anterior; confirmar unidade e cálculo oficiais. | Variável preditora; nulos preenchidos pela mediana do treino. |
| `CouponUsed` | Decimal | Quantidade de cupons utilizados pelo cliente. | Variável preditora; nulos preenchidos pela mediana do treino. |
| `OrderCount` | Decimal | Quantidade de pedidos registrada para o cliente no período de referência da base; confirmar o período na documentação. | Variável preditora; nulos preenchidos pela mediana do treino e denominador da variável calculada. |
| `DaySinceLastOrder` | Decimal | Quantidade de dias desde o último pedido. | Variável preditora; nulos preenchidos pela mediana do treino. |
| `CashbackAmount` | Inteiro | Valor de cashback associado ao cliente. | Variável preditora e numerador da variável calculada. |
| `cashback_por_pedido` | Decimal | Valor de cashback dividido pela quantidade de pedidos (`CashbackAmount / OrderCount`). | Nova variável criada na etapa de Feature Engineering. |

## Observações de preparação

- A base original possui 20 colunas e 5.630 registros.
- `CustomerID` foi retirado de `X`; `Churn` foi separado como variável-alvo.
- A variável `cashback_por_pedido` foi calculada após o tratamento dos valores ausentes e a verificação de que `OrderCount` não continha zero.
- O One-Hot Encoding produziu uma matriz final com 30 colunas preditoras.
