# 📊 Portfólio — Google Advanced Data Analytics

<p align="center">
  <img src="./capa.png" alt="Capa Google Advanced Data Analytics" width="100%">
</p>

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Coursera](https://img.shields.io/badge/Coursera-Google-0056D2?logo=coursera&logoColor=white)

Projetos desenvolvidos no **Certificado Profissional de Análise Avançada de Dados do Google** (Coursera), organizados como **pipelines de análise de dados de ponta a ponta**, da inspeção dos dados brutos até regressão e recomendação de negócio.

---

## 💡 A proposta

Em cada curso do certificado, o projeto final é aplicado a três empresas: **TikTok**, **Waze** e **Automatidata**, uma consultoria fictícia que atende a Comissão de Táxis de Nova York. Normalmente isso gera 9 notebooks soltos, cada um começando do zero.

Em vez disso, **fundi os projetos de cada empresa em um único pipeline contínuo**:

- cada curso vira uma **etapa** que responde a uma pergunta de negócio e alimenta a seguinte;
- os dados são carregados uma única vez, e os atributos criados numa etapa são reaproveitados nas seguintes;
- cada etapa termina com um **resumo executivo** que corresponde a uma página do relatório entregue aos stakeholders;
- uma **conclusão integrada** conecta os achados e aponta os atributos para os modelos das próximas fases.

---

## 🗂️ Projetos

### 🎵 [01 · TikTok — Classificação de alegações vs. opiniões](01-tiktok-classificacao-de-alegacoes/)

<img src="01-tiktok-classificacao-de-alegacoes/images/tiktok_scatter_views_likes.png" width="520" align="right">

**Problema:** preparar os dados para um modelo que classifique vídeos denunciados como *alegação* ou *opinião* e priorize a moderação humana.

**Achados**
- Alegações têm **~100x mais visualizações** que opiniões.
- Autores banidos concentram alegações.
- Contas não verificadas têm alcance **significativamente maior** (p ≈ 2,6e-120).
- Regressão logística prevê `verified_status` com **67% de acurácia**.

📓 [Notebook](01-tiktok-classificacao-de-alegacoes/notebooks/tiktok_pipeline_integrado.ipynb) · 📄 [Relatório](01-tiktok-classificacao-de-alegacoes/reports/relatorio_executivo_tiktok.pdf) · 📄 [Regressão](01-tiktok-classificacao-de-alegacoes/reports/relatorio_executivo_tiktok_regressao.pdf)
<br clear="right">

### 🚗 [02 · Waze — Churn de usuários](02-waze-churn-de-usuarios/)

<img src="02-waze-churn-de-usuarios/images/waze_churn_por_intensidade.png" width="520" align="right">

**Problema:** entender o que leva usuários a abandonar o app, como base para um modelo de previsão de churn.

**Achados**
- Cancelados dirigem **~698 km por dia de condução** (~240% dos retidos).
- O churn cai de **40% para 0%** conforme aumentam os dias de uso.
- O dispositivo **não** faz diferença (p ≈ 0,14).
- Logística: acurácia **82%**, mas recall de churn **~9%** — `activity_days` domina.

📓 [Notebook](02-waze-churn-de-usuarios/notebooks/waze_pipeline_integrado.ipynb) · 📄 [Relatório](02-waze-churn-de-usuarios/reports/relatorio_executivo_waze.pdf) · 📄 [Regressão](02-waze-churn-de-usuarios/reports/relatorio_executivo_waze_regressao.pdf)
<br clear="right">

### 🚕 [03 · Automatidata — Tarifas de táxi em NYC](03-automatidata-tarifas-taxi-nyc/)

<img src="03-automatidata-tarifas-taxi-nyc/images/automatidata_distancia_vs_total.png" width="420" align="right">

**Problema:** preparar os dados para um modelo de regressão que estime a tarifa antes da corrida e encontrar formas de aumentar a receita dos motoristas.

**Achados**
- A relação entre distância e valor é quase linear.
- Há 148 corridas de 0 milha a remover e sazonalidade clara.
- Pagamentos com cartão têm tarifa **maior** (p ≈ 6,8e-12).
- Regressão linear múltipla: **R² ≈ 0,87** e **MAE ≈ US$ 2,13** no teste.

📓 [Notebook](03-automatidata-tarifas-taxi-nyc/notebooks/automatidata_pipeline_integrado.ipynb) · 📄 [Relatório](03-automatidata-tarifas-taxi-nyc/reports/relatorio_executivo_automatidata.pdf)
<br clear="right">

---

## 🔄 Estrutura dos pipelines

<img src="assets/pace/Pace.png" width="100" align="left">

Todos os projetos seguem o framework **PACE** (*Plan, Analyze, Construct, Execute*), usado em todo o certificado para estruturar projetos de dados, e são divididos em quatro etapas:
<br clear="left">

| Etapa | Curso | O que é feito | TikTok | Waze | Automatidata |
|---|---|---|---|---|---|
| **1 · Inspeção** | Fundamentos da Ciência de Dados | Tipos, nulos, estatísticas por grupo, engenharia de atributos | Engajamento × `claim_status` | Perfil de retidos × cancelados | Variáveis-chave e anomalias |
| **2 · EDA** | Vá Além dos Números | Distribuições, outliers, validação, visualização | Engajamento e status do autor | Taxa de churn por padrão de uso | Sazonalidade e geografia |
| **3 · Estatística** | O Poder da Estatística | Estatística descritiva e teste de hipótese | Verificado × não verificado | iPhone × Android | Cartão × dinheiro (A/B) |
| **4 · Regressão** | Análise de Regressão | Modelos de regressão e avaliação | Logística → `verified_status` | Logística → churn | Linear múltipla → `fare_amount` |

### Resultados dos testes de hipótese

| Projeto | Pergunta | t | p-valor | Decisão (α = 0,05) |
|---|---|---:|---:|---|
| TikTok | As visualizações diferem entre contas verificadas e não verificadas? | 25,50 | 2,6 × 10⁻¹²⁰ | ✅ Rejeita H₀ |
| Waze | O número de viagens difere entre iPhone e Android? | 1,46 | 0,143 | ❌ Não rejeita H₀ |
| Automatidata | A tarifa difere entre cartão e dinheiro? | 6,87 | 6,8 × 10⁻¹² | ✅ Rejeita H₀ |

---

## 🛠️ Habilidades demonstradas

| Área | O que foi aplicado |
|---|---|
| **Python para dados** | pandas, NumPy, Matplotlib, Seaborn, SciPy, Jupyter |
| **Preparação de dados** | Análise de valores ausentes (aleatórios ou não), tratamento de infinitos, conversão de datas, imputação de outliers por percentil |
| **Qualidade de dados** | Validação de regras de negócio, detecção de registros impossíveis (distância 0, valores negativos, durações > 24 h) |
| **Análise exploratória** | Distribuições, comparações por grupo, taxas por faixa, séries temporais, simulação para validar hipóteses sobre os dados |
| **Engenharia de atributos** | Taxas de engajamento, intensidade de uso, duração das corridas, variáveis de calendário |
| **Estatística** | Estatística descritiva, intervalos de confiança, teste t de Welch, desenho e limitações de teste A/B |
| **Regressão / ML clássico** | Regressão logística e linear múltipla (scikit-learn), multicolinearidade, upsample, R²/MAE/RMSE, matriz de confusão |
| **Comunicação** | Resumos executivos para stakeholders não técnicos, relatórios de uma página, framework PACE |

---

## 📁 Estrutura do repositório

```
.
├── 01-tiktok-classificacao-de-alegacoes/
│   ├── data/              # conjunto de dados
│   ├── notebooks/         # pipeline integrado (já executado)
│   ├── reports/           # relatórios executivos (etapas 1–3 + regressão)
│   ├── images/            # gráficos exportados pelo notebook
│   └── README.md          # documentação completa do projeto
├── 02-waze-churn-de-usuarios/
├── 03-automatidata-tarifas-taxi-nyc/
├── curso5-fonte/          # notebooks originais do curso de regressão
├── assets/pace/           # ícones do framework PACE
└── requirements.txt
```

## ▶️ Como executar

```bash
git clone https://github.com/Lu1zHenr1qu3/google-advanced-data-analytics-portfolio.git
cd google-advanced-data-analytics-portfolio
python -m venv .venv
.venv\Scripts\activate          # Windows  (Linux/macOS: source .venv/bin/activate)
pip install -r requirements.txt
jupyter notebook
```

Os caminhos dos notebooks são relativos à pasta de cada projeto (`../data`), então basta abrir e executar todas as células.

## 🚀 Roadmap

- [x] Fundamentos da Ciência de Dados: inspeção dos dados
- [x] Vá Além dos Números: análise exploratória e visualização
- [x] O Poder da Estatística: testes de hipótese
- [x] Análise de Regressão: regressão logística (TikTok, Waze) e linear múltipla (Automatidata) → **Etapa 4**
- [ ] Fundamentos de Machine Learning: Random Forest / XGBoost → **Etapa 5**
- [ ] Capstone: projeto final do certificado

---

## 👤 Autor

**Luiz Henrique Santos do Nascimento**

📧 [luiz.hsn.contato@gmail.com](mailto:luiz.hsn.contato@gmail.com) · 🐙 [GitHub](https://github.com/Lu1zHenr1qu3)
