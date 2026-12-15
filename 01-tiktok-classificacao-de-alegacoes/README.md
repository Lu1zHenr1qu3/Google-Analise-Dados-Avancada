# 🎵 TikTok — Classificação de Alegações vs. Opiniões

> Pipeline integrado de análise de dados que une os projetos de fim de curso do TikTok no **Certificado Profissional Google Advanced Data Analytics** (Coursera).

**📓 [Notebook completo](notebooks/tiktok_pipeline_integrado.ipynb)** · **📄 [Relatório executivo (4 páginas)](reports/relatorio_executivo_tiktok.pdf)** · **🗂️ [Dados](data/tiktok_dataset.csv)**

---

## 📌 Sumário executivo

- **19.382 vídeos** denunciados, com classes quase perfeitamente equilibradas: **9.608 alegações** e **9.476 opiniões**.
- **O engajamento é o sinal mais forte de que um vídeo contém uma alegação.** Alegações têm em média **~501 mil visualizações**, contra **~5 mil** das opiniões (~100x). Nenhuma opinião passa de 10 mil visualizações.
- Autores **banidos** ou **em revisão** concentram alegações e têm engajamento muito maior que autores ativos.
- O teste t mostrou que vídeos de contas **não verificadas** têm alcance **significativamente maior** que os de contas verificadas: **t = 25,5; p ≈ 2,6 × 10⁻¹²⁰**.
- A **regressão logística** prevê `verified_status` com **67% de acurácia** (precision/recall ponderados ~69%/67%); `claim_status = opinion` é o preditor mais forte.
- **Recomendação:** priorizar no monitoramento preventivo os vídeos de contas não verificadas e usar as métricas de engajamento, `verified_status` e `author_ban_status` como atributos do futuro classificador.

---

## 🧭 Contexto de negócio

Os usuários do TikTok podem denunciar vídeos que consideram violar os termos de serviço. O volume de denúncias é grande demais para revisão manual, e muitos vídeos denunciados fazem **alegações** (*claims*): afirmações factuais que podem ser falsas. Outros expressam apenas **opiniões**.

A equipe de dados do TikTok quer construir um **modelo de machine learning que classifique cada vídeo como alegação ou opinião**. Com isso, os vídeos com alegações vão para o início da fila de moderação humana. Antes da modelagem, o projeto passa por inspeção dos dados, análise exploratória e testes estatísticos.

| Stakeholder | Papel |
|---|---|
| Rosie Mae Bradshaw | Diretora de Ciência de Dados (destinatária da Etapa 1) |
| Orion Rainier | Cientista de Dados (solicitou a EDA e o teste de hipótese) |
| Willow Jaffey | Líder de Ciência de Dados (pediu os resumos executivos) |

## 🗂️ Dados

`tiktok_dataset.csv` contém **19.382 linhas × 12 colunas**. Cada linha é um vídeo denunciado.

| Coluna | Descrição |
|---|---|
| `claim_status` | **claim** ou **opinion** (variável-alvo) |
| `video_duration_sec` | Duração do vídeo (5 a 60 s) |
| `video_transcription_text` | Transcrição do áudio |
| `verified_status` | Autor **verified** ou **not verified** |
| `author_ban_status` | Autor **active**, **under review** ou **banned** |
| `video_view_count`, `video_like_count`, `video_share_count`, `video_download_count`, `video_comment_count` | Métricas de engajamento |

**Qualidade:** 298 linhas (1,5%) não têm `claim_status`, transcrição nem métricas de engajamento. Não há linhas duplicadas.

---

## 🔄 Pipeline

<img src="../assets/pace/Pace.png" width="80" align="left">

Cada etapa corresponde a um curso do certificado, segue o framework **PACE** (*Plan, Analyze, Construct, Execute*) e termina com um resumo executivo. O [relatório](reports/relatorio_executivo_tiktok.pdf) tem **4 páginas** (uma por etapa, incluindo a regressão).
<br clear="left">

| Etapa | Curso | Pergunta | Técnicas |
|---|---|---|---|
| **1 · Inspeção** | Fundamentos da Ciência de Dados | Como os dados estão organizados e quais variáveis se relacionam com `claim_status`? | `info`/`describe`, `groupby` + `agg`, engenharia de atributos |
| **2 · EDA** | Vá Além dos Números | Como as variáveis se distribuem e o que distingue alegações de opiniões? | Box plots, histogramas, dispersão, detecção de outliers |
| **3 · Estatística** | O Poder da Estatística | O alcance difere entre contas verificadas e não verificadas? | Estatística descritiva, teste t de Welch |
| **4 · Regressão** | Análise de Regressão | Dá para prever se o autor é verificado a partir do vídeo? | Regressão logística, upsample, matriz de confusão |

---

## 1️⃣ Etapa 1 — Inspeção e entendimento dos dados

**Objetivo:** construir o dataframe, compilar informações resumidas e descobrir quais variáveis se relacionam com `claim_status`.

**O que foi feito**
- Inspeção de tipos, valores ausentes e estatísticas descritivas.
- Contagem e proporção das classes de `claim_status`.
- Médias e medianas de engajamento por tipo de vídeo e por status de banimento do autor.
- Criação de **taxas de engajamento por visualização** (`likes_per_view`, `comments_per_view`, `shares_per_view`), para separar o alcance da recepção do vídeo.

**Principais resultados**

| Métrica | Alegação | Opinião |
|---|---:|---:|
| Vídeos | 9.608 | 9.476 |
| Visualizações (média) | 501.029 | 4.956 |
| Visualizações (mediana) | 501.555 | 4.953 |
| Autores banidos | 1.439 | 196 |
| Curtidas por visualização (média, autores ativos) | 0,33 | 0,22 |

- A mediana de compartilhamentos de autores **banidos** (14.468) é **~33x** a de autores ativos (437).
- Quando um vídeo é visto, a taxa de engajamento depende mais do **tipo de conteúdo** do que do status do autor: alegações são mais curtidas, comentadas e compartilhadas por visualização.

<details open>
<summary><b>📄 Slide do relatório — Etapa 1</b></summary>
<br>
<img src="reports/slides/etapa1.png" width="700">
</details>

---

## 2️⃣ Etapa 2 — Análise exploratória e visualização

**Objetivo:** aprofundar a investigação com visualizações, avaliar a qualidade dos dados e decidir o que fazer com os outliers.

**O que foi feito**
- Box plot e histograma de cada variável numérica.
- Contagem de alegações por status de verificação e de banimento.
- Mediana de visualizações por status de banimento e participação de cada classe no total de visualizações.
- Contagem de outliers com um limiar ajustado para distribuições assimétricas (**mediana + 1,5 × IQR**).
- Gráfico de dispersão de visualizações × curtidas por classe.

![Distribuição das visualizações](images/tiktok_distribuicao_visualizacoes.png)

![Alegações por status de verificação e de banimento](images/tiktok_claims_por_status.png)

![Visualizações por status de banimento e por tipo de vídeo](images/tiktok_visualizacoes_ban_e_claim.png)

![Visualizações x curtidas](images/tiktok_scatter_views_likes.png)

**Principais resultados**
- Todas as métricas de engajamento são **fortemente assimétricas à direita**: a maioria dos vídeos tem poucas visualizações, e uma minoria viraliza.
- **Alegações respondem por ~99% do total de visualizações**, embora as duas classes tenham praticamente o mesmo número de vídeos.
- Usuários **verificados** são minoria, mas publicam proporcionalmente mais **opiniões**.
- Foram encontrados entre **2.343 e 3.882 outliers** por métrica. Eles **foram mantidos**: refletem conteúdo viral legítimo, e modelos baseados em árvores são robustos a eles.

<details open>
<summary><b>📄 Slide do relatório — Etapa 2</b></summary>
<br>
<img src="reports/slides/etapa2.png" width="700">
</details>

---

## 3️⃣ Etapa 3 — Teste de hipótese

**Pergunta de pesquisa:** existe diferença estatisticamente significativa no número médio de visualizações entre vídeos de autores **verificados** e **não verificados**?

| Grupo | Vídeos | Visualizações (média) | Visualizações (mediana) |
|---|---:|---:|---:|
| Não verificado | 17.884 | 265.664 | 46.723 |
| Verificado | 1.200 | 91.439 | 6.024 |

- **H₀:** μ não verificado = μ verificado · **H₁:** μ não verificado ≠ μ verificado · **α = 0,05**
- **Teste t de Welch** (variâncias desiguais): **t = 25,50 · p ≈ 2,6 × 10⁻¹²⁰** → **rejeita-se H₀**

![Visualizações por status de verificação](images/tiktok_views_por_verificacao.png)

**Interpretação:** a diferença de alcance entre os grupos não se deve ao acaso. Isso sugere diferenças comportamentais reais. Contas não verificadas publicam conteúdo mais envolvente? Esse conteúdo é alegação ou opinião? Há bots inflando visualizações?

<details open>
<summary><b>📄 Slide do relatório — Etapa 3</b></summary>
<br>
<img src="reports/slides/etapa3.png" width="700">
</details>

---

## 4️⃣ Etapa 4 — Regressão logística

**Pergunta de negócio:** quais características de vídeo estão associadas a `verified_status`?

**O que foi feito**
- Tratamento de nulos e outliers (IQR) em curtidas/comentários.
- Upsample da classe `verified` (~6% → equilíbrio 50/50).
- Remoção de `video_like_count` por multicolinearidade com `video_view_count` (~0,86).
- `LogisticRegression` com one-hot de `claim_status` e `author_ban_status`.

![Correlação das métricas](images/tiktok_correlacao_regressao.png)

![Matriz de confusão](images/tiktok_matriz_confusao_regressao.png)

**Resultados (teste)**

| Classe | Precision | Recall | F1 |
|---|---:|---:|---:|
| verified | 0,74 | 0,52 | 0,61 |
| not verified | 0,63 | 0,82 | 0,71 |
| **accuracy** |  |  | **0,67** |

O preditor com maior coeficiente positivo foi `claim_status_opinion`: vídeos de opinião elevam a chance de o autor ser verificado — alinhado às etapas anteriores.

<details open>
<summary><b>📄 Slide do relatório — Etapa 4</b></summary>
<br>
<img src="reports/slides/etapa4.png" width="700">
</details>

---

## ✅ Conclusão integrada

| Etapa | Principal achado |
|---|---|
| 1 · Inspeção | Classes equilibradas; alegações têm ~100x mais visualizações; autores banidos concentram alegações. |
| 2 · EDA | O engajamento separa visualmente as classes; usuários verificados publicam mais opiniões; 298 linhas sem dados. |
| 3 · Estatística | O status de verificação está associado ao alcance de forma significativa (p ≈ 0). |
| 4 · Regressão | Logística prevê `verified_status` com 67% de acurácia; opinião é o sinal mais forte. |

**A história que os dados contam:** o engajamento é o sinal mais forte de que um vídeo contém uma alegação (Etapas 1 e 2). Esse engajamento não se distribui ao acaso entre os criadores: o status de verificação está ligado a ele (Etapas 3 e 4).

**Recomendações**
1. **Moderação:** dar atenção especial a vídeos de contas não verificadas, cujo alcance médio é ~3x maior.
2. **Modelagem:** usar como atributos candidatos as contagens e taxas de engajamento, `verified_status` e `author_ban_status`, e tratar explicitamente as 298 linhas sem dados.
3. **Próximo passo:** ensembles (Random Forest / XGBoost) para o classificador final claim vs. opinion.

**Limitações:** os dados permitem conclusões sobre **autores** banidos, não sobre **vídeos** banidos. Associação não implica causalidade.

## 🚀 Próximas etapas (em andamento no certificado)

- [x] **Etapa 4 — Análise de regressão:** regressão logística sobre `verified_status`.
- [ ] **Etapa 5 — Machine learning:** classificador alegação × opinião (Random Forest / XGBoost).

---

## ▶️ Como executar

```bash
pip install -r ../requirements.txt
jupyter notebook notebooks/tiktok_pipeline_integrado.ipynb
```

## 📁 Estrutura

```
01-tiktok-classificacao-de-alegacoes/
├── data/tiktok_dataset.csv
├── notebooks/tiktok_pipeline_integrado.ipynb   # pipeline completo, já executado
├── reports/
│   ├── relatorio_executivo_tiktok.pdf          # 4 páginas (inspeção → regressão)
│   └── slides/etapa1-4.png                     # páginas do relatório em imagem
└── images/                                     # gráficos exportados pelo notebook
```

**Ferramentas:** Python · pandas · NumPy · Matplotlib · Seaborn · SciPy · Jupyter

[⬅️ Voltar ao portfólio](../README.md)
