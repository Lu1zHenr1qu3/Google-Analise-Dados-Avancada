# Portfólio — Google Advanced Data Analytics

Projetos desenvolvidos durante o **Certificado Profissional de Análise Avançada de Dados do Google** (Coursera), organizados como **pipelines integrados de ponta a ponta**.

Ao longo do certificado, cada curso traz um projeto de fim de curso para três empresas — **TikTok**, **Waze** e **Automatidata** (consultoria fictícia que atende a Comissão de Táxis de Nova York). Em vez de manter 9 notebooks soltos, **fundi os projetos de cada empresa em um único pipeline**, em que cada curso vira uma etapa que responde a uma pergunta de negócio e alimenta a seguinte.

## Projetos

| # | Projeto | Problema de negócio | Destaques |
|---|---|---|---|
| 01 | [**TikTok — Classificação de alegações**](01-tiktok-classificacao-de-alegacoes/) | Preparar os dados para um modelo que classifique vídeos como *alegação* ou *opinião* e priorize a moderação. | Alegações têm ~100x mais visualizações que opiniões; teste t mostra que contas não verificadas têm alcance significativamente maior (p ≈ 2,6e-120). |
| 02 | [**Waze — Churn de usuários**](02-waze-churn-de-usuarios/) | Entender o que leva usuários a abandonar o app para, no futuro, prever o churn. | Churn cresce com km por dia de condução e cai com a frequência de uso; o dispositivo (iPhone vs. Android) não faz diferença (p ≈ 0,14). |
| 03 | [**Automatidata — Tarifas de táxi em NYC**](03-automatidata-tarifas-taxi-nyc/) | Preparar os dados para um modelo de regressão que estime a tarifa antes da corrida e buscar formas de aumentar a receita dos motoristas. | Distância × valor quase linear; outliers de distância 0; teste A/B mostra tarifa maior em pagamentos com cartão (p ≈ 6,8e-12). |

## Estrutura do pipeline

<img src="assets/pace/Pace.png" width="100" align="left">

Cada projeto segue o framework **PACE** (*Plan, Analyze, Construct, Execute*) e é dividido em três etapas:
<br clear="left">

| Etapa | Curso | O que é feito |
|---|---|---|
| **1 · Inspeção** | Fundamentos da Ciência de Dados | Construção do dataframe, tipos de dados, valores ausentes, estatísticas por grupo e engenharia de atributos. |
| **2 · EDA e visualização** | Vá Além dos Números | Distribuições, outliers, validação de consistência, visualizações para stakeholders. |
| **3 · Estatística** | O Poder da Estatística | Estatística descritiva e teste de hipótese (teste t de Welch / teste A/B). |

Cada etapa termina com um **resumo executivo**, que corresponde a uma página do relatório em PDF de cada projeto (página 1 = Etapa 1, e assim por diante). Ao final, uma **conclusão integrada** conecta os achados das três etapas e aponta os atributos candidatos para os modelos das próximas fases do certificado.

```
.
├── 01-tiktok-classificacao-de-alegacoes/
│   ├── data/          # conjunto de dados do projeto
│   ├── notebooks/     # pipeline integrado (notebook executado)
│   ├── reports/       # relatório executivo (1 página por etapa)
│   ├── images/        # gráficos exportados pelo notebook
│   └── README.md
├── 02-waze-churn-de-usuarios/
├── 03-automatidata-tarifas-taxi-nyc/
├── assets/pace/       # ícones do framework PACE
└── requirements.txt
```

## Habilidades demonstradas

- **Python para dados:** pandas, NumPy, Matplotlib, Seaborn, SciPy
- **Preparação de dados:** valores ausentes, valores infinitos, validação de regras de negócio, imputação de outliers por percentil
- **Análise exploratória:** distribuições, comparações por grupo, séries temporais, simulação para validar hipóteses sobre os dados
- **Estatística:** estatística descritiva, intervalos de confiança, testes de hipótese (teste t de Welch), desenho e limitações de teste A/B
- **Comunicação:** resumos executivos para stakeholders não técnicos, framework PACE

## Como executar

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows  (Linux/macOS: source .venv/bin/activate)
pip install -r requirements.txt
jupyter notebook
```

Abra o notebook de qualquer projeto em `notebooks/` e execute todas as células. Os caminhos são relativos à pasta do notebook (`../data`), então não é preciso configurar nada.

## Próximas etapas do certificado (em andamento)

- **Análise de regressão:** regressão logística (TikTok, Waze) e linear múltipla (Automatidata).
- **Machine learning:** modelos de classificação e previsão com Random Forest / XGBoost.
- **Capstone:** projeto final do certificado.

Os pipelines serão estendidos com uma **Etapa 4** e uma **Etapa 5** à medida que os próximos cursos forem concluídos.

---

**Autor:** Luiz Henrique Santos do Nascimento
