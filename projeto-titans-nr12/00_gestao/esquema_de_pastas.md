# Esquema de pastas (10/12/2026)

**Lógica:** uma pasta por área de trabalho, numerada na ordem em que o projeto avança. As pastas **00 a 06** já existiam; **07 a 12** são novas e cobrem as etapas ainda sem produto (11, 12, 13, 14, 15, 16 e o entregável 26). Cada subpasta tem um `README.md` com entregável do PDF, conteúdo previsto e insumos já existentes.

## Árvore

```
projeto-titans-nr12/
├── 00_gestao/                          decisões, diário, fontes, validação, perguntas, matriz dos 26 entregáveis
├── 01_fundamentacao_academica/         disciplinas e hipóteses
├── 02_etapas/                          uma nota por etapa do PDF (16)
├── 03_artigo/                          estrutura IMRaD
├── 04_dados_e_evidencias/              dados, entrevista, SEO, simulação exploratória
├── 05_prompts_ferramentas/             prompts e resultados do site (Lovable)
├── 06_conteudo_e_criativos/            Etapas 9 e 10: calendário, posts, artes, vídeos
├── 07_midia_paga/                      Etapa 11 (nova)
│   ├── 01_plano/
│   ├── 02_criativos/
│   │   ├── 01_google_search/
│   │   └── 02_meta_ads/
│   ├── 03_rotina_otimizacao/
│   │   └── modelos/
│   ├── 04_simulacao/
│   └── 05_resultados/
├── 08_campanha_e_landing/              Etapas 12 e 13 (nova)
│   ├── 01_campanha/
│   ├── 02_landing/
│   └── 03_teste_ab/
├── 09_funil/                           Etapa 14 (nova)
│   ├── 01_mapa_do_funil/
│   ├── 02_qualificacao_e_vendas/
│   ├── 03_premissas_conversao/
│   └── 04_diagramas/
├── 10_apresentacao_comercial/          Etapa 15 (nova)
│   ├── 01_roteiro_slides/
│   ├── 02_deck/
│   ├── 03_notas_do_vendedor/
│   └── 04_ativos/
├── 11_kpis_e_medicao/                  Etapa 16 (nova)
│   ├── 01_definicao_kpis/
│   ├── 02_plano_de_medicao/
│   ├── 03_dashboard/
│   └── 04_metas_e_baseline/
├── 12_entrega_final/                   Entrega 26 (nova)
│   ├── 01_matriz_entregaveis/
│   ├── 02_apresentacao_final/
│   ├── 03_consolidacao/
│   └── 04_checklist_pre_entrega/
```

## Mapa: etapa → pasta → entregável

| Etapa | Pasta de trabalho | Entregável(is) | Nota da etapa |
|---|---|---|---|
| 11 Mídia paga | `07_midia_paga/` | 20 | `02_etapas/etapa_11.md` (**pronta**, simulação) |
| 12 Campanha digital | `08_campanha_e_landing/01_campanha`, `03_teste_ab` | 21 | `etapa_12.md` |
| 13 Landing page | `08_campanha_e_landing/02_landing` (código segue em `05_prompts_ferramentas`) | 22 | `etapa_13.md` |
| 14 Funil | `09_funil/` | 23 | `etapa_14.md` |
| 15 Apresentação comercial | `10_apresentacao_comercial/` | 25 | `etapa_15.md` |
| 16 KPIs | `11_kpis_e_medicao/` | 24 | `etapa_16.md` |
| Entrega final | `12_entrega_final/` | 26 | — |

## Como cada etapa pendente deve ser desenvolvida

**Etapa 12 — Campanha.** Uma campanha só, "Diagnóstico NR-12", com duas mensagens (inércia e importadas), preenchendo os 12 campos do PDF. Quase tudo já existe: peças em `07_midia_paga`, vídeos e posts em `06`, landing em `05`. O trabalho novo é amarrar nome, duração e indicadores, e desenhar o teste A/B (H2 e H3) com os limites declarados. Prioridade: **1ª**, porque é o que mais reaproveita o que já está pronto.

**Etapa 14 — Funil.** Os 12 passos do PDF, cada um com dono, ferramenta, prazo de resposta e indicador. Há dois pontos em que o funil real ainda é desconhecido: quem responde o lead e como é a venda hoje (indicação, ~5 projetos por ano [E07]). Por isso as taxas de conversão entram como **hipótese com sensibilidade**, e a capacidade de um único responsável técnico [E06] aparece como limite. Entra o critério de **lead qualificado** usado na rotina da Etapa 11. Prioridade: **2ª**.

**Etapa 16 — KPIs.** Escrever depois do funil, porque cada KPI é um passo dele. Cadeia: impressões → cliques/CTR → sessões → `form_submit` → lead qualificado → RFQ → proposta → pedido, com CPL e custo por RFQ. Cada KPI com fórmula, fonte, dono e frequência. Metas só como hipótese, ancoradas no baseline de ~5 projetos [E07]. Painel em planilha. Prioridade: **3ª**.

**Etapa 15 — Apresentação comercial.** Deck de 10 slides com os títulos do PDF. O texto sai das Etapas 1, 4, 5 e 6; as objeções, da matriz da Etapa 5. Entra com marcadores `[PREENCHER]` onde faltam logo, cases, credencial e prazos. O critério do PDF é "um vendedor poderia usar amanhã?", então o teste faz parte da pasta `03_notas_do_vendedor`. Prioridade: **4ª**.

**Entrega 26 — Apresentação final.** Escrita por último, seguindo os pesos do PDF (posicionamento 15%, site 15%, marketing digital 15%). A matriz dos 26 entregáveis (`00_gestao/matriz_entregaveis_26.md`) é o índice. Prioridade: **5ª**.

## Convenções (valem para todas as pastas novas)
- Cada arquivo começa com **status, entregável do PDF e legenda** ([F], [E], [H], [S], [C], [L], `[PREENCHER]`).
- Cada etapa termina com a **regra principal do PDF** (por quê → para quem → conteúdo → objetivo → investimento → destino → resultado) e uma lista de **pendências**.
- Nenhum número entra sem linha em `00_gestao/fontes_e_validacao.md`. Dados da simulação são **[S]**, nunca [C].
- Preço, "gratuito", multa em R$, prazo de jan/2025, "mestres e doutores" e "case de sucesso" seguem proibidos (Etapa 4, seção 6).
- As notas oficiais das etapas 2–5 são `02_etapas/etapa_02.md` a `02_etapas/etapa_05.md`; o histórico consolidado está em `00_gestao/registro_de_alteracoes_etapas_2_a_5_v4.md`.

## Limpeza pendente (não feita automaticamente)
A pasta interna `projeto-titans-nr12/projeto-titans-nr12/` tem versões antigas "não iniciada" das etapas. Os quatro arquivos que só existiam lá (`perguntas_bloqueantes.md`, `matriz_hipoteses_perguntas.md`, `matriz_diferencial_prova.md`, `protocolo_coleta_benchmark.md`) **já foram copiados** para a pasta principal. Depois de conferir, mover a pasta interna para `99_arquivo_duplicado/` ou apagá-la.
