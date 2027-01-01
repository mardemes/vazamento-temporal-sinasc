# Vazamento temporal na predição de baixo peso ao nascer com o SINASC

Código e saídas da análise. O estudo mede quanto do desempenho de modelos de predição de baixo peso ao nascer depende de informações conhecidas só no fim da gestação ou no parto.

## Arquivo

- `vazamento_sinasc.ipynb`: notebook completo, com as saídas em texto da execução usada no artigo. As figuras não foram incluídas; elas são geradas de novo na execução.

## Como executar

1. Abra o notebook no Google Colab.
2. Escolha *Ambiente de execução > Executar tudo*.
3. Para um teste curto, só com o Piauí, mude `MODO_RAPIDO` para `True`.

O notebook baixa os microdados do servidor público do DATASUS, então não há dados neste repositório.

## O que cada parte faz

| Parte | Conteúdo |
|---|---|
| 1 a 3 | Download, campos vazios, conferência com o TabNet e população do estudo |
| 4 | Reprodução aproximada do modelo publicado para São Paulo (doi 10.1590/1516-3180.2025.3373.04052026) |
| 5 | Desempenho por etapa (pergunta 1) e estabilidade por ano |
| 6 | Papel do número de consultas |
| 7 | Modelo de São Paulo aplicado ao Piauí (pergunta 2) |
| 8 | Amostra mínima e curva de aprendizagem por município (pergunta 3) |
| 9 e 10 | Análises de sensibilidade, figuras e resumo |
| 11 | Semanas e tipo de parto em separado; verificação com 2025; mudança no registro do estado civil no Piauí |

## Dados

Sistema de Informações sobre Nascidos Vivos (SINASC), Piauí e São Paulo, 2019 a 2024, e 2025 na verificação adicional. Dados públicos e sem identificação das pessoas.
