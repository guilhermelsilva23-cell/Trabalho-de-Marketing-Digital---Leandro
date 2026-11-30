# Rotina de otimização — R$ 1.000, 21 dias, Google + Meta

**Status:** v1 (30/11/2026) · **Etapa:** 11 · Vale para a simulação (decisão 12) e para uma campanha real
**Princípio:** cada decisão sai de uma **regra escrita** (gatilho → ação → registro), com a métrica que a própria ferramenta informa. Limiares são **[H]**: calibrar na primeira rodada.

---

## 1. Princípios

1. **Pouco dado, decisão cautelosa.** Com R$ 1.000 o volume é pequeno. Decidir por regra de gasto mínimo, não por "parece que".
2. **Uma mudança por vez** em cada campanha, para saber o que causou o efeito.
3. **Qualidade antes de volume.** Lead barato fora do raio ou sem máquina de risco não é resultado.
4. **Registrar tudo** em `modelos/`. Decisão sem registro não conta.
5. **Capacidade é freio.** Um único responsável técnico assina [E06]; mais lead do que capacidade é problema, não sucesso.

## 2. Meta de custo por lead (referência da simulação)

Sem meta de custo não há como dizer se um lead é caro. Fórmula:

`CPL-alvo = ticket × taxa lead→pedido × % do ticket que a Titans aceita gastar em aquisição`

| Parâmetro | Exemplo ilustrativo **[H]** | Fonte do exemplo |
|---|---|---|
| Ticket | R$ 8.000 (adequação de serra pequena) | [E09], não publicável |
| Taxa lead → pedido | 1 em 10 | Hipótese; sem baseline |
| % do ticket em aquisição | 10% | Hipótese; a Titans define |
| **CPL-alvo** | R$ 8.000 × 0,10 × 0,10 = **R$ 80** | Ilustrativo, **não é meta da Titans** |

Com CPL-alvo de R$ 80, R$ 1.000 comprariam cerca de 12 leads: amostra pequena demais para concluir. A tabela de regras usa o símbolo **CPL\*** para esse valor; o grupo substitui por um número justificado.

**Lead qualificado** (o que se conta): (a) empresa dentro de SP + ~200 km [E01]; (b) máquina com risco de lesão (prensa, serra, dobradeira, injetora, célula etc.); (c) quem pede é decisor ou técnico (Personas 1 e 2). Os três critérios vêm da Etapa 5.

## 3. Cadência

| Quando | Tempo | O que fazer |
|---|---|---|
| **Dia 1, antes de ligar** | 30 min | Teste de rastreamento: `form_submit` e `click_whatsapp` disparam? UTM chega no GA4? Anúncio aprovado? Landing abre no celular? |
| **Diária** | 5 min | Gasto vs. orçamento; anúncio reprovado; queda brusca de impressões; termos de pesquisa novos; erro de rastreio |
| **A cada 48 h (Google)** | 10 min | Termos de pesquisa → palavras negativas (R3) |
| **Semanal (fim da fase)** | 30 min | Tabela de regras R4 a R12; realocar a reserva; decidir o que pausar, duplicar ou trocar; preencher `registro_decisoes_semanais.md` |
| **Dia 21** | 60 min | Relatório (`05_resultados/`): o que funcionou, o que não, o que a Titans deve decidir |

Papéis (podem acumular se o grupo for pequeno): **operador de mídia** (configura e lê), **analista** (aplica as regras e registra), **aprovador técnico** (Leandro ou engenheiro da Titans: valida o texto técnico antes de qualquer criativo ir ao ar).

## 4. Regras de decisão

**Dados mínimos antes de decidir:** palavra-chave: gasto ≥ 2 × CPL\*; anúncio responsivo: ≥ 500 impressões; anúncio no Meta: ≥ 1.000 impressões e ≥ R$ 20 de gasto. Abaixo disso, **não decidir**.

| ID | Gatilho | Ação | Plataforma |
|---|---|---|---|
| **R1** | Dias 1 a 3 (aprendizado) | **Não mexer** em orçamento, público ou criativos. Exceção: erro de rastreio, anúncio reprovado ou termo claramente fora de contexto | Ambas |
| **R2** | `form_submit` não aparece nos testes do dia 1 | Parar e corrigir antes de gastar | Ambas |
| **R3** | Termo de pesquisa irrelevante (curso, treinamento, o que é, norma, prova, vaga, download etc.) com gasto > R$ 10 ou 3 cliques | Adicionar como **palavra negativa** | Google |
| **R4** | Palavra-chave com gasto ≥ 2 × CPL\*, **0 conversões** e CTR abaixo da média do grupo | **Pausar** a palavra | Google |
| **R5** | Palavra-chave com CTR bom e 0 conversões | Não pausar ainda: aplicar o diagnóstico R9 (provável problema de landing) | Google |
| **R6** | Anúncio responsivo com recursos de eficácia "baixa" após ≥ 500 impressões | **Trocar** esses títulos ou descrições por variações novas | Google |
| **R7** | Parcela perdida por **classificação** alta | Melhorar relevância do anúncio e da página (índice de qualidade) antes de subir lance | Google |
| **R8** | Parcela perdida por **orçamento** alta **e** CPL ≤ CPL\* | Pedir parte da reserva (R10) | Google |
| **R9** | **Diagnóstico de funil** (ver 5) | Corrigir o elo que falha | Ambas |
| **R10** | Fechamento semanal | **Realocar a reserva** e até 30% do orçamento da plataforma pior para a que tem menor custo por lead qualificado. Nunca zerar uma plataforma antes da fase 3 | Ambas |
| **R11** | CTR (link) < metade da mediana dos anúncios do conjunto, após dados mínimos | **Pausar** o anúncio | Meta |
| **R12** | Frequência > 2,5 em 7 dias (público pequeno) | Trocar criativo ou ampliar o público | Meta |
| **R13** | Duas notas de diagnóstico de qualidade "abaixo da média" | Substituir o criativo (mudar a mensagem, não só a cor) | Meta |
| **R14** | Anúncio vencedor (menor CPC de link **e** mais visitas qualificadas) | **Duplicar** com variação do texto de abertura, mantendo o original | Meta |
| **R15** | CPL caiu mas % de leads qualificados também caiu | **Não escalar.** Rever segmentação e termos | Ambas |
| **R16** | Leads por semana > capacidade informada pela Titans | **Pausar** C8/C9 promovidos; manter só busca de fundo | Ambas |

## 5. Diagnóstico de funil (R9)

| O que se vê | Onde está o problema | O que mexer |
|---|---|---|
| CTR baixo, impressões altas | Mensagem ou público | Criativo, título, segmentação |
| CTR bom, visitas à landing baixas | Clique não vira visita (carregamento, link) | Velocidade e link de destino |
| Visita boa, `form_start` baixo | Oferta ou página não convencem | Título da landing, prova, entregável do diagnóstico |
| `form_start` bom, `form_submit` baixo | Fricção no formulário | Nº de campos, mensagem de privacidade |
| Muitos `form_submit`, poucos qualificados | Público errado | Geografia, cargos, palavras negativas |
| Leads qualificados, poucas propostas | Etapa comercial | Passa para o funil (Etapa 14) |

## 6. Como rodar em modo simulação

1. **Rodada 0 (previsão):** preencher `04_simulacao/previsao_ferramentas.md` com a previsão do Keyword Planner e a estimativa de alcance do Meta para o orçamento de cada fase.
2. **Cenários:** para cada plataforma, usar três valores de CTR, CPC e conversão da landing (pessimista, base, otimista) em `04_simulacao/cenarios_sensibilidade.md`.
3. **Rodadas semanais:** aplicar as regras R1 a R16 ao resultado do cenário e registrar a decisão. A rodada seguinte parte da decisão anterior.
4. **Comparar** os três cenários: a rotina deve levar a decisões razoáveis nos três.
5. **Marcar tudo como [S].** Nada disso vai ao artigo como resultado de campanha.

Disciplinas aplicáveis (a confirmar com a ementa, `mapa_disciplinas.md`): **Pesquisa Operacional** (regra de realocação R10 como alocação de recurso escasso) e **Estatística** (por que a amostra pequena limita a conclusão).

## 7. Encerramento

Ao fim do dia 21, a pergunta é: **qual combinação de plataforma e mensagem teve menor custo por lead qualificado, com que confiança e o que a Titans precisa decidir antes de gastar de verdade?** O relatório lista também o que não foi possível medir.
