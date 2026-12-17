# Dashboard BI — Telemetria F1 25

Levantamento de dados de telemetria das minhas sessões no F1 25 e dashboard de BI com modelo fato-dimensão.

Projeto da disciplina de Levantamento de Dados do curso de IA e Ciência de Dados (Anhanguera).

## O que é

- 45 voltas em 11 sessões: Interlagos antes da calibração do volante G29, Interlagos depois da calibração, Melbourne, as melhores voltas das 4 corridas do lobby de segunda-feira (07/12/2026), 3 voltas analisadas da calibração do kit de molas RSE em Interlagos (15/12/2026) e as melhores voltas válidas das 3 sessões do modo novo em 16/12/2026 (Interlagos x2 e Monza).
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
- Calibração do kit de molas RSE TrueSpring (S8, Interlagos, 15/12/2026): elastômero médio, deadzone 0, linearidade 0, saturação do freio subindo em degraus — volta 10 com saturação 0 (1:16.157, limpa), volta 17 com saturação 20 (1:15.092; validade e setores sem fonte, registrados em branco) e volta 19 com saturação 30 (1:15.480, limpa), calibração fechada em 30. A sessão completa teve 24 voltas, 17 limpas e volta ideal de 1:14.336; só as 3 voltas analisadas entram na base, sem contagem de travamentos (a análise foi por traço do Flowix, não pelo contador do PyFy).
- Modo novo (S9–S11, 16/12/2026): cockpit, sem assistências, linha de corrida desligada e câmbio manual cheio, com meias antiderrapantes e regra de não rebobinar — zero flashbacks nas três sessões. Estreia em Interlagos (S9): 5 voltas, 3 válidas, melhor válida 1:15.989 (volta 2). Volume em Interlagos (S10): 14 voltas registradas, 9 válidas, melhor válida 1:15.113 (volta 9) e ideal 1:14.203 — tempo do modo antigo recuperado no modo mais difícil. Volume em Monza (S11): 14 voltas registradas, 5 válidas, melhor válida 1:29.418 (volta 12) e ideal 1:28.572. Só as voltas analisadas entram na base.
- Corridas do lobby 07/12/2026 (S4–S7): melhores voltas — Melbourne 1:27.801, Imola 1:28.426, Austria 1:12.775, Interlagos (chuva) 1:22.890. Nota: o PyFy registra TC + ABS ligados nas corridas de Austria e Interlagos, e só câmbio sugerido + linha em Melbourne e Imola — a origem dessa diferença (lobby ou gravação) ainda está em aberto, então essas voltas não entram na comparação antes/depois da calibração.

## Ferramentas

Excel, modelagem de dados (fato-dimensão), análise estatística, HTML.
