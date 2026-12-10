# Etapa 12 — Campanha digital NR-12

**Status:** [x] estruturada e integrada (v2, 10/12/2026); campanha pronta para revisão e configuração, mas **não publicada**.
**Entregável do PDF:** 21 — campanha digital.
**Dependências:** Etapas 4–11 e 13; a página de destino é a landing `/adequacao-nr-12/diagnostico`.
**Evidência:** [F] fato com fonte · [E] relato do professor · [H] hipótese · [S] simulação · `[PREENCHER]` dado da Titans.

## 1. Decisão estratégica

A campanha não vende “marketing” nem uma adequação genérica. Ela leva uma empresa industrial, dentro de São Paulo e região, a pedir um **Diagnóstico NR-12** para transformar uma preocupação concreta em uma lista priorizada de ações. “Máquina importada” é um gancho de aquisição e uma variação de mensagem; não é a redefinição da oferta.

A campanha será tratada como **simulação acadêmica** enquanto não houver autorização de investimento, preço, capacidade de atendimento e destino operacional dos leads. Os R$ 1.000 da Etapa 11 são uma alocação simulada: R$ 600 Google Search, R$ 200 Meta Ads e R$ 200 de reserva.

## 2. Ficha da campanha

| Campo | Definição | Estado |
|---|---|---|
| Nome | `TNR12 — Diagnóstico NR-12 — SP — 2026` | [H] nome de trabalho |
| Problema | A empresa sabe que uma máquina preocupa, ou recebeu uma importada, mas não sabe o que priorizar nem como documentar | [E]/[H] |
| Oferta | Diagnóstico NR-12; check-up de máquina importada como variação de mensagem | Decisão integrada |
| Público | Engenharia/manutenção/SST e gerência industrial; SP + raio aproximado de 200 km | [E]/[H] |
| Mensagem A | “Você já sabe qual máquina preocupa? Comece pelo diagnóstico.” | [H] baseada em E05/E14 |
| Mensagem B | “Máquina importada: confira enquadramento, documentação e comando antes de operar.” | [F]/[E] |
| Canais | Google Search e Meta na simulação; LinkedIn, YouTube e Instagram principalmente orgânicos | Etapas 8 e 11 |
| Peças | RSA, quatro anúncios Meta, posts C8/C9 e vídeos V2/V3 | Produzido/pendente de aprovação |
| Destino | `/adequacao-nr-12/diagnostico` com UTM | Protótipo; publicação pendente |
| CTA | “Solicite um diagnóstico NR-12” / “Peça o check-up da sua máquina importada” | Definido |
| Duração | 21 dias em três fases de 7 dias | [S] plano |
| Investimento | R$ 1.000 simulados | [S] |
| KPI primário | Pedido de diagnóstico qualificado | Etapa 16 |

## 3. Arquitetura e percurso

`Anúncio ou conteúdo` → `página-pilar /adequacao-nr-12` ou anúncio direto → `landing /adequacao-nr-12/diagnostico` → `form_view` → `form_start` → `form_submit` → aviso ao responsável → triagem → visita/conversa → proposta por degrau → RFQ → venda.

A página-pilar é indexável e educa; a landing é específica de campanha e deve permanecer `noindex, follow` para evitar canibalização. O formulário recolhe cargo, empresa, contacto, localização, tipo de máquina, origem (nacional/importada), quantidade, mensagem, UTMs e consentimento LGPD.

## 4. Plano de teste

| Teste | Variação A | Variação B | Métrica primária | Limite |
|---|---|---|---|---|
| H2 — oferta | Diagnóstico | Projeto/adequação | `form_submit` qualificado | Não comparar sem mesma audiência e período |
| H3 — enquadramento | Técnico/risco | Medo de multa/autuação | Pedido qualificado por sessão | Não usar valor de multa sem fonte; a versão de medo é apenas hipótese |
| Mensagem | Inércia | Máquina importada | CPL qualificado e taxa visita→pedido | Resultado indicativo, não prova de mercado |

O plano detalhado está em `08_campanha_e_landing/03_teste_ab/plano_teste_ab.md`. Com o orçamento simulado, não há amostra para significância estatística; o uso é exploratório.

## 5. Critérios de lançamento

A campanha fica bloqueada até: landing publicada e testada no celular; domínio e UTMs definidos; preço/escopo/prazo do diagnóstico definidos; aviso de novo lead encaminhado a uma pessoa; política de privacidade aprovada; eventos testados; texto técnico aprovado pelo Leandro/engenheiro; capacidade mensal informada; e regra de atendimento no raio confirmada.

## 6. Entregáveis e ligações

- Plano e criativos: `07_midia_paga/`.
- Briefing da landing: `08_campanha_e_landing/02_landing/briefing_landing_diagnostico.md`.
- Funil e SLA: `09_funil/`.
- Apresentação de vendas: `10_apresentacao_comercial/`.
- Medição: `11_kpis_e_medicao/`.
- Resultado simulado: `07_midia_paga/05_resultados/relatorio_simulacao_template.md`.

## 7. Pendências responsáveis

- **Titans/Leandro:** preço, prazo, capacidade, política, aprovação técnica e destino dos leads.
- **Grupo:** configurar UTMs/eventos, conferir a landing, preencher os cenários e preparar as peças.
- **Marketing:** só activar mídia após o checklist de lançamento; registar todas as decisões.
