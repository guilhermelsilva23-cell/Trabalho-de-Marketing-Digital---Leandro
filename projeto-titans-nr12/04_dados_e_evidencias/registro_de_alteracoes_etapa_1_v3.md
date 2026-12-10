# Registro de alterações — Etapa 1 (v2 de 26/10 para v3 de 08/12/2026)
Origem: análise da Etapa 1 feita pelo Manus (11 pontos de inconsistência) conferida contra o repositório. Cada linha diz **o que mudou**, **em qual arquivo** e **a origem**.

## 1. Alterações

| Ponto do Manus | Arquivo | O que mudou |
|---|---|---|
| 1. Decisão antiga sobre o recorte | `02_etapas/etapa_01_resposta.md` | Cabeçalho e §12 reescritos: importadas = segmento e gancho de campanha (decisão 13). Pendência "decidir recorte" retirada |
| 1 (propagação) | `01_fundamentacao_academica/hipoteses_de_pesquisa.md` | Pergunta central revisada; H1 marcada como hipótese **da campanha de importadas** |
| 1 (propagação) | `00_gestao/decisoes.md` | Decisão 1 marcada como revisada (remete à 13) |
| 1 (propagação) | `03_artigo/estrutura_artigo.md` | Introdução (item 3) alinhada ao novo recorte |
| 2. Afirmações sobre a Titans | `etapa_01_resposta.md` §0, §3, §4, §10 | Quatro níveis (requisito, capacidade relatada, proposta, hipótese); fluxo tratado como `[P]`; coluna "status de capacidade" por fase, com códigos `[E##]` |
| 3. "Laudo + ART" | `etapa_01_resposta.md` §2, §7, §9, §10, §11 | Formulação condicional: "responsabilidade técnica conforme o escopo contratado, com ART quando aplicável"; "um único responsável técnico" só como relato `[E06]`; CREA sem resposta `[E18]` |
| 4. Manual em português | `etapa_01_resposta.md` §2 | Citados 12.13.2, 12.12.4 e 12.5.17; NBR 16746 como norma técnica; frase comercial passa a "verifica documentação, instruções e idioma conforme o equipamento e o ano"; `[VERIFICAR NORMA]` no âmbito temporal |
| 5. Aplicações amplas demais | `etapa_01_resposta.md` §6 | Três grupos: sustentadas por relato (máquinas antigas, importadas, serra de perfil), gancho de campanha, ilustrativas. Coluna "prioridade de mercado" removida |
| 6. Resultados misturados | `etapa_01_resposta.md` §7 | Separados em entregáveis controláveis, benefícios esperados e resultados que não se prometem |
| 7. Revisão técnica | `etapa_01_resposta.md` §4, §5.2, §15.2 | Normas classificadas (obrigatória, técnica de referência, método não obrigatório); HRN só se confirmado; ISO 13855 fora do texto; `[REVISÃO TÉCNICA]` nos pontos de engenharia; "atinge a categoria" qualificado |
| 8. Seção financeira | `etapa_01_resposta.md` §3, §13 | "Custo de multa" vira categoria de impacto potencial; R$ 8–20 mil como ordem de grandeza `[E09]`; H4 não comprovada |
| 9. Pendências | `etapa_01_resposta.md` §15 | Três estados: resolvido e incorporado, pendente da Titans, hipótese para etapas seguintes |
| 10. Versão curta desatualizada | `02_etapas/etapa_01_entender_solucao.md` | Virou resumo executivo + checklist; o texto original ficou como "briefing histórico" (seção D), sem apagar o histórico |
| Status | `etapa_01_resposta.md`, `00_gestao/matriz_entregaveis_26.md` | **Parcial** nos entregáveis 01 e 02, com o que falta |
| Decisão | `00_gestao/decisoes.md` | Nova decisão 15 (reclassificação e v3) |
| Diário | `00_gestao/diario_de_bordo.md` | Linha de 08/12/2026 |
| Pendência de relatório (§3 do relatório de validação) | `etapa_01_resposta.md` §2 | Correção de "Penalidades" aplicada (Portaria 1.758/2026); normas chinesas acrescentadas |

## 2. Achado novo (não estava na análise do Manus)

`F10` é citado 45 vezes no repositório e `F12` a `F21` também, mas `00_gestao/fontes_e_validacao.md` só definia **F1 a F9**. Foram acrescentadas linhas para **F10, F16, F19, F20 e F21** (usados na Etapa 1), a partir da descrição que aparece em `relatorio_de_validacao.md` e `dados_validados.md`, com **link marcado `[L]`**. **F12, F13, F14, F15, F17 e F18 continuam sem linha** (pendência registrada no próprio arquivo). Nenhum link foi inventado.

## 3. Não alterado de propósito

- Etapas 2 a 16, posts, roteiros, mídia e site: não foram tocados. Há menções a "laudo + ART" e "importadas" nesses arquivos que podem precisar do mesmo ajuste de redação, mas estão fora do escopo desta revisão.
- Nenhum dado, preço, prazo, credencial, CREA, ART, cliente ou case foi inventado.

## 4. Fazer manualmente no repositório

- **Apagar a pasta interna duplicada** `projeto-titans-nr12/projeto-titans-nr12/` (a `etapa_01_resposta.md` e a `etapa_01_entender_solucao.md` de lá são idênticas às antigas). Antes, conferir se `perguntas_bloqueantes.md`, `matriz_diferencial_prova.md` e `protocolo_coleta_benchmark.md` já existem na pasta principal (o registro v3 diz que parte já foi incorporada). Não apaguei nada.
- `README.md` da raiz: as linhas de `05_prompts_ferramentas` e `06_conteudo_e_criativos` aparecem duas vezes na tabela; e vale indicar que a versão oficial da Etapa 1 é `02_etapas/etapa_01_resposta.md`.
- Preencher os links de F10 e F16–F21.
