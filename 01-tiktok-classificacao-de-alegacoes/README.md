# TikTok — Classificação de Alegações vs. Opiniões

> Pipeline integrado dos projetos de fim de curso do TikTok no Certificado Google Advanced Data Analytics.

## Problema

O TikTok recebe um grande volume de denúncias de vídeos. A equipe de dados quer um **modelo de machine learning que classifique cada vídeo como _alegação_ (claim) ou _opinião_**, para priorizar a fila de moderação humana. Antes de modelar, é preciso entender os dados, explorar o que diferencia as duas classes e testar hipóteses sobre o comportamento dos criadores.

**Dados:** 19.382 vídeos denunciados, com status de alegação, duração, transcrição, status de verificação e de banimento do autor e métricas de engajamento (visualizações, curtidas, compartilhamentos, downloads e comentários).

## Pipeline

| Etapa | Curso | Pergunta | Resultado |
|---|---|---|---|
| **1 · Inspeção** | Fundamentos da Ciência de Dados | Quais variáveis se relacionam com `claim_status`? | Classes equilibradas (9.608 alegações e 9.476 opiniões). Alegações têm média de ~501 mil visualizações, contra ~5 mil das opiniões. Autores banidos concentram alegações. |
| **2 · EDA** | Vá Além dos Números | O que distingue alegações de opiniões? | Engajamento muito assimétrico; nenhuma opinião passa de 10 mil visualizações. Usuários verificados publicam mais opiniões. 298 linhas sem dados. Outliers mantidos (conteúdo viral). |
| **3 · Estatística** | O Poder da Estatística | Contas verificadas e não verificadas têm alcance diferente? | Sim. Teste t de Welch: t = 25,5, p ≈ 2,6e-120. Contas não verificadas têm ~265,7 mil visualizações médias contra ~91,4 mil das verificadas. |

![Alegações por status de verificação e de banimento](images/tiktok_claims_por_status.png)

![Visualizações x curtidas](images/tiktok_scatter_views_likes.png)

![Visualizações por status de verificação](images/tiktok_views_por_verificacao.png)

## Conclusão

O engajamento é o sinal mais forte de que um vídeo contém uma alegação, e ele não se distribui ao acaso entre os criadores: o status de verificação está ligado ao alcance de forma estatisticamente significativa. **Atributos candidatos para o classificador:** contagens e taxas de engajamento, `verified_status` e `author_ban_status`, com tratamento explícito das 298 linhas sem dados.

**Recomendação de negócio:** dar atenção especial, no monitoramento preventivo, a vídeos de contas não verificadas, cujo alcance médio é muito maior.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| [`notebooks/tiktok_pipeline_integrado.ipynb`](notebooks/tiktok_pipeline_integrado.ipynb) | Pipeline completo, executado, com as três etapas e a conclusão integrada |
| [`reports/relatorio_executivo_tiktok.pdf`](reports/relatorio_executivo_tiktok.pdf) | Relatório executivo — uma página por etapa |
| [`data/tiktok_dataset.csv`](data/tiktok_dataset.csv) | Conjunto de dados |
| [`images/`](images/) | Gráficos exportados pelo notebook |

**Ferramentas:** Python · pandas · NumPy · Matplotlib · Seaborn · SciPy
