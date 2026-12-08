# Dashboard BI — Telemetria F1 25

Levantamento de dados de telemetria das minhas sessões no F1 25 e dashboard de BI com modelo fato-dimensão.

Projeto da disciplina de Levantamento de Dados do curso de IA e Ciência de Dados (Anhanguera).

## O que é

- 39 voltas em 7 sessões: Interlagos antes da calibração do volante G29, Interlagos depois da calibração, Melbourne e as melhores voltas das 4 corridas do lobby de segunda-feira (07/12/2026).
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
- Melhor volta válida em Time Trial: 1:15.145 (Interlagos) — a volta mais rápida do conjunto é 1:12.775 (Austria, corrida do lobby)
- Corridas do lobby 07/12/2026 (S4–S7): melhores voltas — Melbourne 1:27.801, Imola 1:28.426, Austria 1:12.775, Interlagos (chuva) 1:22.890. Nota: o PyFy registra TC + ABS ligados nas corridas de Austria e Interlagos, e só câmbio sugerido + linha em Melbourne e Imola — a origem dessa diferença (lobby ou gravação) ainda está em aberto, então essas voltas não entram na comparação antes/depois da calibração.

## Ferramentas

Excel, modelagem de dados (fato-dimensão), análise estatística, HTML.
