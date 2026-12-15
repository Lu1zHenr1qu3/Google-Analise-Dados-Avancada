# 🚕 Automatidata — Tarifas de Táxi em Nova York (NYC TLC)

> Pipeline integrado de análise de dados que une os projetos de fim de curso da Automatidata no **Certificado Profissional Google Advanced Data Analytics** (Coursera).

**📓 [Notebook completo](notebooks/automatidata_pipeline_integrado.ipynb)** · **📄 [Relatório executivo (4 páginas)](reports/relatorio_executivo_automatidata.pdf)** · **🗂️ [Dados](data/2017_Yellow_Taxi_Trip_Data.csv)**

---

## 📌 Sumário executivo

- **22.699 corridas** de táxis amarelos de Nova York em 2017, sem valores ausentes, mas com **anomalias**:
  - 148 corridas de **0 milha** com cobrança;
  - 14 corridas com **valor total negativo**;
  - 33 corridas **sem passageiro**;
  - 49 corridas com **duração impossível**.
- **A distância explica a maior parte da tarifa**: a relação entre distância e valor total é quase linear, com uma faixa fixa de ~52 a 70 USD para o aeroporto JFK.
- **Sazonalidade:** o volume cai no **verão** (jul–set) e em **fevereiro**; **quinta-feira** é o dia de maior receita.
- **Teste A/B:** quem paga com **cartão** paga tarifa média maior (**13,43 USD**) do que quem paga em **dinheiro** (**12,21 USD**), com **t = 6,87; p ≈ 6,8 × 10⁻¹²**.
- A **regressão linear múltipla** estima a tarifa **antes da corrida** com **R² ≈ 0,87** no teste e **MAE ≈ US$ 2,13**, usando médias por rota e horário de pico.
- **Recomendação:** remover as corridas de distância 0 antes da modelagem e incentivar pagamentos com cartão para aumentar a receita dos motoristas.

---

## 🧭 Contexto de negócio

A **Automatidata** é uma consultoria de dados fictícia. Ela foi contratada pela **Comissão de Táxis e Limusines de Nova York (NYC TLC)**, órgão que licencia e regula mais de 200 mil veículos de aluguel na cidade.

A TLC quer um **modelo de regressão que estime a tarifa de uma corrida antes de ela começar**. Ao longo do projeto, também pediu análises para encontrar formas de **gerar mais receita para os motoristas**.

| Stakeholder | Papel |
|---|---|
| DeShawn | Gerente de dados da Automatidata (destinatário da Etapa 1) |
| Luana Rodriquez | Analista de Dados Sênior (solicitou a EDA e o teste A/B) |
| Uli King | Gerente de Projetos (trouxe a demanda tarifa × pagamento) |

## 🗂️ Dados

`2017_Yellow_Taxi_Trip_Data.csv` contém **22.699 linhas × 17 colunas**. Cada linha é uma corrida.

| Coluna | Descrição |
|---|---|
| `tpep_pickup_datetime` / `tpep_dropoff_datetime` | Data e hora de embarque e desembarque |
| `passenger_count` | Número de passageiros |
| `trip_distance` | Distância em milhas |
| `RatecodeID` | Tarifa aplicada: 1 = padrão, 2 = JFK, 3 = Newark, 4 = Nassau/Westchester, 5 = negociada |
| `PULocationID` / `DOLocationID` | Zonas de embarque e desembarque |
| `payment_type` | 1 = cartão, 2 = dinheiro, 3 = sem cobrança, 4 = disputa |
| `fare_amount` / `tip_amount` / `total_amount` | Tarifa do taxímetro / gorjeta / valor total |

**Atributos criados:** `trip_duration_min`, `month`, `day`.

---

## 🔄 Pipeline

<img src="../assets/pace/Pace.png" width="80" align="left">

Cada etapa corresponde a um curso do certificado, segue o framework **PACE** (*Plan, Analyze, Construct, Execute*) e termina com um resumo executivo. O [relatório](reports/relatorio_executivo_automatidata.pdf) tem **4 páginas** (uma por etapa, incluindo a regressão linear múltipla).
<br clear="left">

| Etapa | Curso | Pergunta | Técnicas |
|---|---|---|---|
| **1 · Inspeção** | Fundamentos da Ciência de Dados | Quais variáveis preveem a tarifa? Há valores incomuns? | Ordenação, filtros, `groupby`, análise por tipo de pagamento |
| **2 · EDA** | Vá Além dos Números | Como as corridas se distribuem no tempo e no espaço? Que outliers tratar? | Box plots, séries por mês e dia, simulação, dispersão |
| **3 · Teste A/B** | O Poder da Estatística | Quem paga com cartão paga tarifas maiores? | Estatística descritiva, teste t de Welch |
| **4 · Regressão** | Análise de Regressão | Dá para estimar a tarifa antes da corrida? | Regressão linear múltipla, R², resíduos |

---

## 1️⃣ Etapa 1 — Inspeção e entendimento dos dados

**Objetivo:** inspecionar os dados da TLC, identificar as variáveis-chave para prever tarifas e encontrar valores incomuns.

**O que foi feito**
- Inspeção de tipos, valores ausentes e estatísticas descritivas.
- Ordenação por `trip_distance` e por `total_amount` (20 maiores e 20 menores) para encontrar anomalias.
- Distribuição dos tipos de pagamento e gorjeta média por tipo.
- Valor médio por fornecedor e gorjeta média por número de passageiros.

**Principais resultados**

| Achado | Valor |
|---|---|
| Corridas com distância 0 | 148 |
| Corridas com valor total negativo | 14 (todas em **disputa** ou **sem cobrança**) |
| Maior valor total | 1.200,29 USD por uma corrida de 2,6 milhas |
| Pagamentos com cartão / em dinheiro | 15.265 / 7.267 |
| Gorjeta média: cartão / dinheiro | **2,73 USD / 0 USD** (gorjetas em dinheiro não são registradas) |
| Valor médio por fornecedor (1 / 2) | 16,30 / 16,32 USD |

**Variáveis-chave para o modelo:** `trip_distance` e `total_amount`. O `payment_type` influencia fortemente a gorjeta registrada.

<details open>
<summary><b>📄 Slide do relatório — Etapa 1</b></summary>
<br>
<img src="reports/slides/etapa1.png" width="700">
</details>

---

## 2️⃣ Etapa 2 — Análise exploratória e visualização

**Objetivo:** visualizar as distribuições, entender a sazonalidade e a geografia das corridas e decidir como tratar os outliers.

**O que foi feito**
- Conversão das datas e cálculo da duração de cada corrida.
- Box plots e histogramas de distância, duração, valor total e gorjeta.
- Gorjetas por fornecedor e por número de passageiros.
- Corridas e receita por **mês** e por **dia da semana**.
- Distância média por local de desembarque, validada com uma **simulação** de pontos sorteados de uma distribuição normal.
- Distribuição de corridas por local e dispersão de **distância × valor total**, reproduzindo a visualização do Tableau do relatório.

![Distribuição da distância](images/automatidata_distribuicao_distancia.png)

![Corridas e receita por mês e por dia da semana](images/automatidata_sazonalidade.png)

![Distância x valor total](images/automatidata_distancia_vs_total.png)

![Corridas por local de desembarque](images/automatidata_corridas_por_local.png)

**Principais resultados**
- A maioria das corridas tem **menos de 2 milhas** e custa entre **5 e 15 USD**. Metade dura entre **~7 e ~18 minutos**.
- **Distância e valor total têm relação quase linear.** As corridas de **distância 0 com cobrança** (em vermelho) fogem do padrão.
- **Sazonalidade:**
  - **Por mês:** quedas em julho, agosto, setembro e fevereiro.
  - **Por dia da semana:** quinta-feira tem a maior receita (57,2 mil USD). Sábado teve só 35 corridas a menos, mas faturou ~6 mil USD a menos.
- Os **locais de desembarque** estão distribuídos de forma uniforme no espaço, mas **poucos locais concentram a maior parte das corridas** (provavelmente aeroportos e pontos turísticos).
- **Solução proposta:** remover as corridas com distância 0 e planejar o tratamento dos demais outliers.

<details open>
<summary><b>📄 Slide do relatório — Etapa 2</b></summary>
<br>
<img src="reports/slides/etapa2.png" width="700">
</details>

---

## 3️⃣ Etapa 3 — Teste A/B

**Pergunta de pesquisa:** existe relação entre o tipo de pagamento e o valor da tarifa? Quem paga com **cartão** paga mais do que quem paga em **dinheiro**?

> **Premissa:** assume-se que os clientes foram **sorteados** em dois grupos, um obrigado a pagar com cartão e outro em dinheiro. Sem isso, não seria possível tirar conclusões causais.

| Tipo de pagamento | Corridas | Tarifa média (USD) | Tarifa mediana (USD) |
|---|---:|---:|---:|
| Cartão de crédito | 15.265 | 13,43 | 9,50 |
| Dinheiro | 7.267 | 12,21 | 9,00 |

- **H₀:** não há diferença na tarifa média entre cartão e dinheiro · **H₁:** há diferença · **α = 0,05**
- **Teste t de Welch:** **t = 6,87 · p ≈ 6,8 × 10⁻¹²** → **rejeita-se H₀**

![Tarifa por tipo de pagamento](images/automatidata_tarifa_por_pagamento.png)

**Interpretação:** incentivar pagamentos com cartão tende a gerar mais receita para os motoristas. A TLC pode, por exemplo, colocar avisos de que *"pagamentos com cartão são preferidos"* e orientar os motoristas a informar isso aos passageiros.

**Limitação:** os dados reais **não** vêm de um experimento aleatorizado. É bem possível que **a tarifa determine o tipo de pagamento**: passageiros sem dinheiro suficiente preferem o cartão em corridas mais caras.

<details open>
<summary><b>📄 Slide do relatório — Etapa 3</b></summary>
<br>
<img src="reports/slides/etapa3.png" width="700">
</details>

---

## 4️⃣ Etapa 4 — Regressão linear múltipla

**Pergunta de negócio:** dá para estimar `fare_amount` **antes** da corrida?

**O que foi feito**
- Cap de outliers em tarifa/duração (fator IQR × 6).
- Engenharia de `mean_distance` e `mean_duration` por par PU→DO (disponíveis no dispatch).
- Indicador `rush_hour` (dias úteis, 6–10h ou 16–20h).
- `LinearRegression` com features padronizadas.

![mean_duration × fare](images/automatidata_mean_duration_vs_fare.png)

![Resíduos](images/automatidata_residuos_regressao.png)

**Resultados**

| Split | R² | MAE | RMSE |
|---|---:|---:|---:|
| Treino | 0,840 | 2,19 | 4,23 |
| Teste | **0,868** | **2,13** | 3,79 |

`mean_distance` e `mean_duration` dominam os coeficientes; a faixa de US$ 52 (JFK / Ratecode 2) permanece visível nos resíduos. No relatório: **R² 0,87 · MAE 2,1 · RMSE 3,8**.

<details open>
<summary><b>📄 Slide do relatório — Etapa 4</b></summary>
<br>
<img src="reports/slides/etapa4.png" width="700">
</details>

---

## ✅ Conclusão integrada

| Etapa | Principal achado |
|---|---|
| 1 · Inspeção | `trip_distance` e `total_amount` são as variáveis-chave; a gorjeta só é registrada no cartão; há totais negativos e corridas de 0 milha. |
| 2 · EDA | A relação entre distância e valor é quase linear; há sazonalidade clara; recomenda-se remover as corridas de distância 0. |
| 3 · Teste A/B | O pagamento com cartão está associado a uma tarifa média significativamente maior (p ≈ 7 × 10⁻¹²). |
| 4 · Regressão | R² ≈ 0,87 com médias por rota + rush hour — baseline sólido para a tarifa pré-corrida. |

**A história que os dados contam:** a tarifa de uma corrida é explicada principalmente pela **distância/duração** (Etapas 1, 2 e 4). A **forma de pagamento** também está associada ao valor (Etapas 1 e 3).

**Recomendações**
1. **Limpeza:** remover as corridas de distância 0, os totais negativos, as durações impossíveis e as corridas com 0 passageiro.
2. **Modelagem:** usar a tarifa estimada e `RatecodeID` (JFK) como inputs do próximo modelo de ML.
3. **Negócio:** incentivar o pagamento com cartão.
4. **Dados:** confirmar com a TLC que a amostra representa bem a base completa.

## 🚀 Próximas etapas (em andamento no certificado)

- [x] **Etapa 4 — Análise de regressão:** regressão linear múltipla para prever `fare_amount` antes da corrida.
- [ ] **Etapa 5 — Machine learning:** modelo para prever se o cliente dará uma gorjeta generosa.

---

## ▶️ Como executar

```bash
pip install -r ../requirements.txt
jupyter notebook notebooks/automatidata_pipeline_integrado.ipynb
```

## 📁 Estrutura

```
03-automatidata-tarifas-taxi-nyc/
├── data/2017_Yellow_Taxi_Trip_Data.csv
├── notebooks/automatidata_pipeline_integrado.ipynb   # pipeline completo, já executado
├── reports/
│   ├── relatorio_executivo_automatidata.pdf          # 4 páginas (inspeção → regressão)
│   └── slides/etapa1-4.png
└── images/                                           # gráficos exportados pelo notebook
```

**Ferramentas:** Python · pandas · NumPy · Matplotlib · Seaborn · SciPy · scikit-learn · Jupyter

[⬅️ Voltar ao portfólio](../README.md)
