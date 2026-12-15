# 🚗 Waze — Churn (cancelamento) de Usuários

> Pipeline integrado de análise de dados que une os projetos de fim de curso do Waze no **Certificado Profissional Google Advanced Data Analytics** (Coursera).

**📓 [Notebook completo](notebooks/waze_pipeline_integrado.ipynb)** · **📄 [Relatório (etapas 1–3)](reports/relatorio_executivo_waze.pdf)** · **📄 [Relatório (regressão)](reports/relatorio_executivo_waze_regressao.pdf)** · **🗂️ [Dados](data/waze_dataset.csv)**

---

## 📌 Sumário executivo

- **14.999 usuários**, dos quais **82% foram retidos e 18% cancelaram** no mês. Os 700 rótulos ausentes não seguem nenhum padrão.
- **Quem cancela dirige muito, mas em poucos dias.** O usuário cancelado mediano dirige **~698 km por dia de condução**, cerca de **240%** do usuário retido (~290 km), e usa o app em **menos da metade dos dias**.
- **A frequência de uso protege contra o churn:** **40%** de quem não dirigiu nenhum dia cancelou, contra **0%** de quem dirigiu 30 dias.
- **O dispositivo não importa.** A taxa de churn é igual em iPhone e Android, e o teste t não encontrou diferença no número de viagens (**t = 1,46; p ≈ 0,143**).
- A **regressão logística** atinge **82% de acurácia**, mas o **recall de churn é ~9%** — muitos cancelamentos passam despercebidos; `activity_days` é o preditor dominante.
- **Recomendação:** investigar o perfil dos "super motoristas" (possivelmente profissionais) e focar o modelo de churn em atributos de **padrão de uso**, não de plataforma.

---

## 🧭 Contexto de negócio

O Waze é um app gratuito de navegação colaborativa. A liderança quer aumentar o crescimento **reduzindo o churn mensal**, ou seja, o número de usuários que desinstalam ou deixam de usar o app.

O objetivo final do projeto é um **modelo de machine learning que preveja quais usuários vão cancelar**, permitindo ações proativas de retenção. Antes disso, é preciso entender quem cancela e por quê.

| Stakeholder | Papel |
|---|---|
| May Santner | Gerente de Projetos de Análise de Dados (destinatária da Etapa 1) |
| Chidi Ga | Analista de Dados Sênior (solicitou a EDA e o teste t) |
| Harriet Hadzic | Diretora de Análise de Dados (revisa o notebook da EDA) |
| Sylvester Esperanza | Gerente de Projeto (trouxe a demanda iPhone × Android) |

## 🗂️ Dados

`waze_dataset.csv` contém **14.999 linhas × 13 colunas**. Cada linha é um usuário, com dados do último mês.

| Coluna | Descrição |
|---|---|
| `label` | **retained** ou **churned** (variável-alvo) |
| `sessions` / `drives` | Vezes que abriu o app / viagens de pelo menos 1 km no mês |
| `total_sessions` | Estimativa do total de sessões desde o cadastro |
| `n_days_after_onboarding` | Dias desde o cadastro |
| `total_navigations_fav1` / `fav2` | Navegações para o 1º / 2º local favorito |
| `driven_km_drives` / `duration_minutes_drives` | Km e minutos dirigidos no mês |
| `activity_days` / `driving_days` | Dias com o app aberto / dias dirigindo no mês |
| `device` | **iPhone** ou **Android** |

**Atributos criados:** `km_per_drive`, `km_per_driving_day`, `drives_per_driving_day`, `percent_sessions_in_last_month`.

---

## 🔄 Pipeline

<img src="../assets/pace/Pace.png" width="80" align="left">

Cada etapa corresponde a um curso do certificado, segue o framework **PACE** (*Plan, Analyze, Construct, Execute*) e termina com um resumo executivo. Esse resumo corresponde a uma página do [relatório](reports/relatorio_executivo_waze.pdf).
<br clear="left">

| Etapa | Curso | Pergunta | Técnicas |
|---|---|---|---|
| **1 · Inspeção** | Fundamentos da Ciência de Dados | Os dados estão completos? Como retidos e cancelados se diferenciam? | Análise de nulos, medianas por grupo, engenharia de atributos |
| **2 · EDA** | Vá Além dos Números | Quais comportamentos se associam ao churn? Os dados são consistentes? | Box plots, histogramas, taxa de churn por faixa, validação de regras, imputação de outliers |
| **3 · Estatística** | O Poder da Estatística | O número médio de viagens difere entre iPhone e Android? | Estatística descritiva, teste t de Welch |
| **4 · Regressão** | Análise de Regressão | Quais variáveis predizem o churn? | Regressão logística, coeficientes, recall |

---

## 1️⃣ Etapa 1 — Inspeção e entendimento dos dados

**Objetivo:** inspecionar os dados de usuários, avaliar os valores ausentes e descobrir o que diferencia usuários retidos de cancelados.

**O que foi feito**
- Comparação das estatísticas das 700 linhas sem rótulo com as linhas completas, inclusive por dispositivo.
- Proporção de retidos × cancelados.
- **Medianas** por grupo, para que os outliers não distorçam o retrato do usuário típico.
- Criação de atributos de intensidade de uso e análise do churn por dispositivo.

**Principais resultados (medianas)**

| Métrica | Cancelados | Retidos |
|---|---:|---:|
| Viagens no mês | 50 | 47 |
| Dias com o app aberto | 8 | 17 |
| Dias dirigindo | 6 | 14 |
| Km dirigidos no mês | 3.653 | 3.465 |
| **Km por dia de condução** | **698** | **290** |
| **Viagens por dia de condução** | **10** | **4** |
| % de usuários de iPhone | 64,9% | 64,4% |

- Os valores ausentes são **aleatórios**: médias, desvios e proporção iPhone/Android são iguais aos das linhas completas.
- Independentemente do churn, esses usuários **dirigem muito**. A amostra provavelmente não representa o motorista típico.

<details open>
<summary><b>📄 Slide do relatório — Etapa 1</b></summary>
<br>
<img src="reports/slides/etapa1.png" width="700">
</details>

---

## 2️⃣ Etapa 2 — Análise exploratória e visualização

**Objetivo:** visualizar as distribuições, validar a consistência dos dados e identificar os comportamentos associados ao churn.

**O que foi feito**
- Tratamento de valores infinitos (divisão por `driving_days = 0`).
- Box plot e histograma das 8 variáveis de uso.
- Validação da regra de negócio `driving_days ≤ activity_days`.
- **Taxa de churn** por km por dia de condução e por número de dias dirigindo.
- Análise da proporção de sessões que ocorreram no último mês.
- Imputação de outliers no **percentil 95** em uma cópia para modelagem (`df_modelagem`).

![Taxa de churn por intensidade de uso](images/waze_churn_por_intensidade.png)

| Dias dirigindo no mês | 0 | 1 | 5 | 10 | 15 | 20 | 25 | 30 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **Taxa de churn** | 40% | 37% | 26% | 21% | 12% | 6% | 4% | 0% |

![Distribuição de km dirigidos](images/waze_distribuicao_km.png)

![Dias dirigindo vs. dias ativos](images/waze_validacao_dias.png)

![Usuários com 40% ou mais das sessões no último mês](images/waze_sessoes_ultimo_mes.png)

**Principais resultados**
- Quase todas as variáveis são **assimétricas à direita** ou **uniformes**.
- **O churn aumenta com a distância por dia de condução** (correlação positiva) e **cai com o número de dias dirigindo** (correlação negativa).
- **Dados problemáticos:**
  - valores impossíveis em `driven_km_drives` (até 15 mil km por dia de condução);
  - `activity_days` vai até 31 e `driving_days` só até 30, o que sugere meses diferentes.
- **Anomalia:** metade dos usuários teve **≥ 42% de todas as sessões só no último mês**, embora o tempo mediano de cadastro seja de quase **5 anos**.
- Nenhum usuário viola a regra `driving_days ≤ activity_days`.

<details open>
<summary><b>📄 Slide do relatório — Etapa 2</b></summary>
<br>
<img src="reports/slides/etapa2.png" width="700">
</details>

---

## 3️⃣ Etapa 3 — Teste de hipótese

**Pergunta de pesquisa:** motoristas que usam **iPhone** têm o mesmo número médio de viagens que motoristas que usam **Android**?

![Usuários por dispositivo e por churn](images/waze_dispositivo_e_churn.png)

| Dispositivo | Usuários | Viagens (média) | Viagens (mediana) |
|---|---:|---:|---:|
| iPhone | 9.672 | 67,9 | 48 |
| Android | 5.327 | 66,2 | 47 |

- **H₀:** μ iPhone = μ Android · **H₁:** μ iPhone ≠ μ Android · **α = 0,05**
- **Teste t de Welch** sobre os dados originais, sem imputação: **t = 1,46 · p ≈ 0,143** → **não se rejeita H₀**

![Viagens por dispositivo](images/waze_viagens_por_dispositivo.png)

**Interpretação:** a pequena diferença observada é compatível com o acaso. Como a experiência é a mesma nos dois sistemas, mudanças temporárias de marketing ou de interface podem gerar dados úteis sobre o churn.

<details open>
<summary><b>📄 Slide do relatório — Etapa 3</b></summary>
<br>
<img src="reports/slides/etapa3.png" width="700">
</details>

---

## 4️⃣ Etapa 4 — Regressão logística (churn)

**Pergunta de negócio:** quais variáveis predizem se o usuário vai cancelar?

**O que foi feito**
- Drop dos 700 rótulos ausentes; imputação de outliers no p95; feature `professional_driver`.
- Remoção de `sessions` e `driving_days` por multicolinearidade.
- `LogisticRegression` com `stratify` no split (classe desbalanceada).

![Correlação](images/waze_correlacao_regressao.png)

![Importância das features](images/waze_importancia_features.png)

![Matriz de confusão](images/waze_matriz_confusao_regressao.png)

**Resultados (teste):** acurácia **0,82** · churn precision **0,52** · churn recall **0,09**.

📄 [Relatório executivo da regressão](reports/relatorio_executivo_waze_regressao.pdf)

---

## ✅ Conclusão integrada

| Etapa | Principal achado |
|---|---|
| 1 · Inspeção | 18% de churn; nulos aleatórios; cancelados dirigem ~698 km por dia de condução (~240% dos retidos). |
| 2 · EDA | O churn cresce com km por dia e cai com a frequência de uso; há inconsistências entre variáveis de dias e uma concentração suspeita de sessões no último mês. |
| 3 · Estatística | O dispositivo não afeta o número de viagens (p ≈ 0,14). |
| 4 · Regressão | `activity_days` domina; recall de churn ~9% — baseline interpretável, mas insuficiente sozinho. |

**A história que os dados contam:** o churn do Waze **não é uma questão de plataforma**. A proporção de cancelados e o volume de viagens são iguais em iPhone e Android (Etapas 1 e 3). O que diferencia quem cancela é o **padrão de uso**: usuários que dirigem distâncias muito longas em poucos dias cancelam mais, e usuários frequentes quase nunca cancelam (Etapas 1, 2 e 4).

**Recomendações**
1. **Coletar mais dados sobre os "super motoristas"**: o motivo de dirigirem tanto pode ser o mesmo pelo qual o app não os atende.
2. **Esclarecer com a equipe do Waze** as inconsistências entre `sessions`, `activity_days` e `driving_days` e a concentração de sessões no último mês.
3. **Modelagem:** usar `activity_days`, `km_per_driving_day` e `professional_driver` como atributos candidatos; `device` tem baixo valor preditivo.
4. **Próximo passo:** Random Forest / XGBoost para melhorar o recall de churn.

## 🚀 Próximas etapas (em andamento no certificado)

- [x] **Etapa 4 — Análise de regressão:** regressão logística binomial para estimar a probabilidade de churn.
- [ ] **Etapa 5 — Machine learning:** Random Forest / XGBoost sobre `df_modelagem`.

---

## ▶️ Como executar

```bash
pip install -r ../requirements.txt
jupyter notebook notebooks/waze_pipeline_integrado.ipynb
```

## 📁 Estrutura

```
02-waze-churn-de-usuarios/
├── data/waze_dataset.csv
├── notebooks/waze_pipeline_integrado.ipynb   # pipeline completo, já executado
├── reports/
│   ├── relatorio_executivo_waze.pdf          # etapas 1–3
│   ├── relatorio_executivo_waze_regressao.pdf
│   └── slides/etapa1-3.png
└── images/                                   # gráficos exportados pelo notebook
```

**Ferramentas:** Python · pandas · NumPy · Matplotlib · Seaborn · SciPy · scikit-learn · Jupyter

[⬅️ Voltar ao portfólio](../README.md)
