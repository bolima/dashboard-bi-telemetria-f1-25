# Dashboard BI — Telemetria F1 25

Levantamento de dados de telemetria das minhas sessões no F1 25 e dashboard de BI com modelo fato-dimensão.

Projeto da disciplina de Levantamento de Dados do curso de IA e Ciência de Dados (Anhanguera).

## O que é

- 35 voltas em 3 sessões: Interlagos antes da calibração do volante G29, Interlagos depois da calibração e Melbourne.
- Tabela fato de voltas e dimensão de curvas.
- O dashboard compara o antes e o depois da calibração e mostra a perda de tempo por curva.

## Arquivos

- `index.html` — dashboard interativo (abre no navegador)
- `Levantamento_de_Dados_Dashboard_BI_Telemetria_F1_25.xlsx` — planilha com o dashboard, análise estatística, base fato, dimensões e dicionário de dados
- `base_fato_voltas_f1.csv` — tabela fato de voltas
- `base_dim_curvas_f1.csv` — dimensão de curvas

## Resultados

- Voltas válidas: 31,3% antes da calibração → 85,7% depois
- Travamentos severos por volta: 6,25 → 4,57
- Melhor volta válida: 1:15.145 (Interlagos)

## Ferramentas

Excel, modelagem de dados (fato-dimensão), análise estatística, HTML.
