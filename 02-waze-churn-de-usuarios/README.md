# Waze — Churn (cancelamento) de Usuários

> Pipeline integrado dos projetos de fim de curso do Waze no Certificado Google Advanced Data Analytics.

## Problema

O Waze quer crescer **reduzindo o churn mensal**, ou seja, o número de usuários que desinstalam ou deixam de usar o app. O objetivo final é um **modelo que preveja quais usuários vão cancelar**, permitindo ações proativas de retenção. Antes disso, é preciso entender quem cancela e por quê.

**Dados:** 14.999 usuários com rótulo de retenção (*retained*/*churned*), sessões, viagens, km e minutos dirigidos, dias de atividade e de condução no mês, tempo desde o cadastro e dispositivo (iPhone/Android).

## Pipeline

| Etapa | Curso | Pergunta | Resultado |
|---|---|---|---|
| **1 · Inspeção** | Fundamentos da Ciência de Dados | Os dados estão completos? Como retidos e cancelados se diferenciam? | 700 rótulos ausentes, sem padrão. Churn de 18%. O cancelado mediano dirige ~698 km por dia de condução (~240% dos retidos) e usa o app em menos da metade dos dias. |
| **2 · EDA** | Vá Além dos Números | Que comportamentos se associam ao churn? | Churn cresce com a distância por dia de condução e cai com o número de dias dirigindo (40% entre quem não dirigiu e 0% entre quem dirigiu 30 dias). Foram encontradas inconsistências em `activity_days`/`driving_days` e uma concentração suspeita de sessões no último mês. Outliers imputados no percentil 95 para modelagem. |
| **3 · Estatística** | O Poder da Estatística | O número médio de viagens difere entre iPhone e Android? | Não. Teste t de Welch: t = 1,46, p ≈ 0,143. |

![Taxa de churn por intensidade de uso](images/waze_churn_por_intensidade.png)

![Viagens por dispositivo](images/waze_viagens_por_dispositivo.png)

## Conclusão

O churn do Waze **não depende da plataforma**: a proporção de cancelados e o volume de viagens são equivalentes em iPhone e Android. O que diferencia quem cancela é o **padrão de uso**. Usuários que dirigem distâncias muito longas em poucos dias (possivelmente motoristas profissionais) cancelam mais, e usuários frequentes quase nunca cancelam. **Atributos candidatos para o modelo de churn:** `km_per_driving_day`, `driving_days`, `activity_days` e `percent_sessions_in_last_month`.

**Recomendações:** coletar mais dados sobre os "super motoristas"; esclarecer com a equipe do Waze as inconsistências entre `sessions`, `activity_days` e `driving_days`; e realizar testes t em outras variáveis.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| [`notebooks/waze_pipeline_integrado.ipynb`](notebooks/waze_pipeline_integrado.ipynb) | Pipeline completo, executado, com as três etapas e a conclusão integrada |
| [`reports/relatorio_executivo_waze.pdf`](reports/relatorio_executivo_waze.pdf) | Relatório executivo — uma página por etapa |
| [`data/waze_dataset.csv`](data/waze_dataset.csv) | Conjunto de dados |
| [`images/`](images/) | Gráficos exportados pelo notebook |

**Ferramentas:** Python · pandas · NumPy · Matplotlib · Seaborn · SciPy
