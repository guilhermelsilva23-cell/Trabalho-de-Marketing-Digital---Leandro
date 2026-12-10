# Etapa 14 — Funil de marketing e vendas NR-12

**Status:** [x] estruturado e integrado (v2, 10/12/2026); taxas são hipóteses e o SLA depende da Titans.
**Entregável do PDF:** 23 — funil com caminho, responsáveis, ferramentas e indicadores.

## 1. Funil operacional

| # | Passo | Dono | Ferramenta/registro | SLA de trabalho | KPI |
|---:|---|---|---|---|---|
| 1 | Exposição a conteúdo/anúncio | Marketing | Google/Meta/LinkedIn/YouTube | Conforme calendário | impressões qualificadas |
| 2 | Clique para página | Marketing | UTMs + GA4 | imediato | sessões por origem |
| 3 | Leitura da página | Marketing | GA4 | imediato | scroll, tempo, CTA |
| 4 | Formulário iniciado | Marketing | `form_start` | imediato | taxa form_start/sessão |
| 5 | Pedido enviado | Lead | `form_submit` | imediato | leads |
| 6 | Aviso recebido | Marketing/Titans | e-mail/webhook/banco | até 15 min após teste; confirmar real | leads entregues |
| 7 | Triagem | Comercial/Titans | ficha de qualificação | 1 dia útil | leads qualificados |
| 8 | Contacto/conversa | Comercial/Titans | WhatsApp/telefone | 1 dia útil após triagem | taxa de contacto |
| 9 | Visita/diagnóstico | Responsável técnico | agenda + relatório | `[PREENCHER]` | diagnósticos realizados |
| 10 | Proposta por degrau | Comercial/técnico | proposta | `[PREENCHER]` | propostas |
| 11 | RFQ/negociação | Comercial | e-mail/CRM | `[PREENCHER]` | RFQs |
| 12 | Venda/execução | Titans | contrato/OS | `[PREENCHER]` | vendas e receita |

## 2. Qualificação mínima

Lead qualificado é empresa dentro da área atendida; tem máquina ou parque com risco relevante; informa tipo/origem/quantidade; e é pessoa técnica, decisora ou encaminha para quem decide. “Curso”, “vaga”, pedido fora da região ou dúvida sem intenção de projecto ficam como não qualificados, mas devem ser registados para não distorcer o funil.

## 3. Handoff e capacidade

O formulário deve gerar uma ficha com origem, UTM, consentimento, problema, localização, máquina e próximo passo. Nenhuma promessa de visita, preço ou prazo pode ser feita pelo marketing. A capacidade do responsável técnico é um freio: se leads qualificados superarem a capacidade, pausar criativos de topo e manter apenas a busca de fundo, registando a decisão R16 da Etapa 11.

## 4. Evidência e limitações

O histórico indica cerca de cinco projectos NR-12 em 12 meses [E07], mas isso não é taxa de conversão. Percentuais ficam como `[H]` em `09_funil/03_premissas_conversao/premissas.md` e devem ser substituídos apenas com dados do CRM/planilha. O diagrama está em `09_funil/04_diagramas/funil_nr12.md`.
