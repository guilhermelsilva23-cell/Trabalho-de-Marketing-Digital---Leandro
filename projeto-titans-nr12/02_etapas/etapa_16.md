# Etapa 16 — KPIs e medição

**Status:** [x] modelo de medição estruturado (v2, 10/12/2026); baseline e metas reais pendentes de GA4/Search Console/CRM e dados da Titans.
**Entregável do PDF:** 24 — KPIs, plano de medição, dashboard, baseline e metas.

## 1. Princípio

Medir o percurso completo, de origem até RFQ/proposta/venda. Curtidas e seguidores são sinais secundários; o KPI central é **pedido de diagnóstico qualificado**, seguido por RFQ, proposta e venda. Os números simulados da Etapa 11 nunca entram como campanha real.

## 2. KPIs principais

| KPI | Fórmula | Fonte | Frequência | Dono | Leitura |
|---|---|---|---|---|---|
| Sessões qualificadas | sessões com UTM em página NR-12/landing | GA4 | semanal | Marketing | volume por canal |
| CTR de anúncio | cliques ÷ impressões | Google/Meta | 48 h/semanal | Mídia | aderência da mensagem |
| CPC | custo ÷ cliques | Google/Meta | semanal | Mídia | eficiência de tráfego |
| Taxa de início | `form_start` ÷ `form_view` | GA4 | semanal | Marketing | clareza/oferta |
| Conversão de lead | `form_submit` ÷ sessões landing | GA4 | semanal | Marketing | eficácia da página |
| Leads qualificados | leads que cumprem região, máquina e papel | triagem/CRM | semanal | Titans | qualidade real |
| CPL qualificado | gasto ÷ leads qualificados | mídia + CRM | semanal | Marketing | aquisição útil |
| Tempo de resposta | primeiro contacto − submissão | CRM/e-mail | semanal | Titans | velocidade comercial |
| Taxa lead→diagnóstico | diagnósticos ÷ leads qualificados | CRM | mensal | Titans | avanço |
| Taxa diagnóstico→proposta | propostas ÷ diagnósticos | CRM | mensal | Titans | adequação do escopo |
| Taxa proposta→RFQ | RFQs ÷ propostas | CRM | mensal | Titans | intenção de compra |
| Taxa RFQ→venda | vendas ÷ RFQs | CRM | mensal | Titans | resultado final |
| Receita por origem | receita atribuída à origem | CRM + UTMs | mensal | Titans | retorno comercial |

## 3. Plano de instrumentação

Eventos: `page_view`, `form_view`, `form_start`, `form_submit`, `click_whatsapp`, `click_rfq`, `scroll_75`. Parâmetros: `source`, `medium`, `campaign`, `content`, `term`, página, tipo/origem da máquina e consentimento. GA4/Pixel só carregam após consentimento conforme o protótipo; isso pode subcontar e deve ser compensado pela pergunta “Como conheceu a Titans?” e pela mensagem pré-preenchida.

Search Console mede impressões, cliques, CTR e posição da página-pilar. CRM/planilha acrescenta estado do lead, qualificação, diagnóstico, proposta, RFQ e venda; sem esse elo não se pode afirmar ROI.

## 4. Baseline e metas

Baseline conhecido: Instagram 188 seguidores e LinkedIn da Titans 301 em 23/11/2026 [S/print]; aproximadamente cinco projectos NR-12 em 12 meses [E07]. Não são metas nem baseline de conversão digital. As metas iniciais devem ser preenchidas após 4 semanas sem mídia ou com a primeira rodada identificada:

- `[PREENCHER]` sessões landing/mês;
- `[PREENCHER]` pedidos de diagnóstico/mês;
- `[PREENCHER]` leads qualificados/mês;
- `[PREENCHER]` tempo máximo de resposta;
- `[PREENCHER]` RFQs e propostas/mês;
- `[PREENCHER]` capacidade mensal do responsável.

## 5. Decisões de leitura

Se CTR é baixo, rever mensagem/público. Se há visita sem formulário, rever oferta/página. Se há formulário sem qualificação, rever segmentação e formulário. Se há leads qualificados sem proposta, rever atendimento/escopo. Se CPL baixa mas qualidade baixa, não escalar. Se os leads excedem a capacidade, aplicar R16 da rotina de mídia.

## 6. Ficheiros associados

Definições: `11_kpis_e_medicao/01_definicao_kpis/dicionario_kpis.md`; eventos e UTMs: `02_plano_de_medicao/plano_rastreamento.md`; painel: `03_dashboard/modelo_dashboard.md`; metas: `04_metas_e_baseline/baseline_metas.md`.
