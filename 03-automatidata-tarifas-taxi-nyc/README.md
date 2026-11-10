# Automatidata — Tarifas de Táxi em Nova York (NYC TLC)

> Pipeline integrado dos projetos de fim de curso da Automatidata no Certificado Google Advanced Data Analytics.

## Problema

A **Automatidata** (consultoria fictícia) foi contratada pela **Comissão de Táxis e Limusines de Nova York (TLC)** para construir um **modelo de regressão que estime a tarifa de uma corrida antes de ela começar**. A TLC também pediu análises para encontrar formas de **aumentar a receita dos motoristas**.

**Dados:** 22.699 corridas de táxis amarelos em 2017, com data e hora de embarque e desembarque, distância, número de passageiros, zonas de embarque e desembarque, tipo de tarifa, tipo de pagamento, tarifa, gorjeta, taxas e valor total.

## Pipeline

| Etapa | Curso | Pergunta | Resultado |
|---|---|---|---|
| **1 · Inspeção** | Fundamentos da Ciência de Dados | Quais variáveis preveem a tarifa? Há valores incomuns? | `trip_distance` e `total_amount` são as variáveis-chave. A gorjeta média é de 2,73 USD em cartão e 0 em dinheiro (gorjetas em dinheiro não são registradas). Há 148 corridas de 0 milha e 14 com total negativo. |
| **2 · EDA** | Vá Além dos Números | Como as corridas se distribuem e quais outliers tratar? | A relação entre distância e valor é quase linear. O volume cai no verão e em fevereiro, e quinta-feira é o dia de maior receita. Os locais de desembarque são uniformes no espaço (validado por simulação), mas o tráfego se concentra em poucos deles. Recomendação: remover as corridas de distância 0. |
| **3 · Teste A/B** | O Poder da Estatística | Quem paga com cartão paga tarifas maiores? | Sim. Teste t de Welch: t = 6,87, p ≈ 6,8e-12. Tarifa média de 13,43 USD em cartão contra 12,21 USD em dinheiro. |

![Distância x valor total](images/automatidata_distancia_vs_total.png)

![Corridas e receita por mês e dia da semana](images/automatidata_sazonalidade.png)

![Tarifa por tipo de pagamento](images/automatidata_tarifa_por_pagamento.png)

## Conclusão

A tarifa é explicada principalmente pela **distância**, mas a **forma de pagamento** também está associada ao valor, tanto pela gorjeta quanto pela própria tarifa. **Atributos candidatos para o modelo de regressão:** `trip_distance`, duração calculada, `RatecodeID`, horário/dia/mês e zonas de embarque e desembarque, após remover distâncias zero, totais negativos e durações impossíveis.

**Recomendação de negócio:** incentivar o pagamento com cartão, por exemplo com avisos nos táxis e orientação verbal dos motoristas. **Limitação:** o teste A/B pressupõe que o tipo de pagamento foi sorteado; na prática, é provável que corridas mais caras levem ao uso do cartão, e não o contrário.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| [`notebooks/automatidata_pipeline_integrado.ipynb`](notebooks/automatidata_pipeline_integrado.ipynb) | Pipeline completo, executado, com as três etapas e a conclusão integrada |
| [`reports/relatorio_executivo_automatidata.pdf`](reports/relatorio_executivo_automatidata.pdf) | Relatório executivo — uma página por etapa |
| [`data/2017_Yellow_Taxi_Trip_Data.csv`](data/2017_Yellow_Taxi_Trip_Data.csv) | Conjunto de dados |
| [`images/`](images/) | Gráficos exportados pelo notebook |

**Ferramentas:** Python · pandas · NumPy · Matplotlib · Seaborn · SciPy
