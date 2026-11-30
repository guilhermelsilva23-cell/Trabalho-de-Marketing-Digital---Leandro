# Plano de mídia — R$ 1.000 (simulação acadêmica)

**Status:** v1 (30/11/2026) · **Entregável do PDF:** 20 · **Etapa:** 11
**Legenda:** **[F]** fato com fonte · **[E]** relato do Prof. Leandro · **[H]** hipótese · **[S]** simulado · `[PREENCHER]` dado que só a Titans tem

---

## 1. Premissa (decisão 12)

Os R$ 1.000 **não serão gastos**. O grupo executa a campanha como simulação: usa as previsões que as próprias ferramentas dão sem gasto (Google Keyword Planner, estimativa de alcance do Meta) e roda a rotina de otimização sobre cenários. Todo resultado é **[S]**. A rotina foi escrita para valer igual se a Titans liberar verba real.

## 2. A pergunta do PDF e a resposta

> A Titans disponibilizou R$ 1.000 para conseguir novos clientes. Como investir?

**Resposta:** concentrar em **Google Search** (quem já procura a solução), testar a mensagem de inércia no **Meta** com verba menor e **reservar 20%** para decidir com dado. Não dividir igualmente entre plataformas, como o PDF exige.

## 3. Onde está o cliente e em que momento da jornada

| Momento | Situação do comprador | Plataforma | Por quê | Peça |
|---|---|---|---|---|
| **Busca ativa** (meio/fundo) | Já sabe que precisa e pesquisa "adequação NR-12", "diagnóstico NR-12", "laudo NR-12" | **Google Search** | Intenção explícita; o clique já é de quem quer contratar. Os concorrentes dominam a busca local (Etapa 3), então é preciso estar lá | RSA do grupo 1 |
| **Busca de importada** (meio) | Máquina nova chegou ou vai chegar e a dúvida é se atende à norma | **Google Search** | Intenção específica e pouco disputada [H] | RSA do grupo 2 |
| **Não está buscando** (topo) | Conhece o risco e adia [E05][E14]. Ninguém pesquisa "vou deixar para depois" | **Meta (Feed e Instagram)** | Interrompe quem não está em modo de busca; testa a mensagem de inércia | A1, A2, B1, B2 |
| Decisor por cargo | Gerente de planta, manutenção, engenharia | LinkedIn Ads | Melhor segmentação por cargo (Etapa 8), **mas fora do plano-base**: a verba é pequena para a plataforma e o mínimo diário precisa ser conferido no momento da execução [H]. LinkedIn segue como canal **orgânico** principal | — |
| Autoridade | Quer ver o responsável técnico em ação | YouTube (orgânico) | Vídeo técnico já planejado (Etapa 10); anúncio em vídeo não cabe em R$ 1.000 | VT |

> **Divergência a decidir:** a Etapa 9 cita C8 e C9 como candidatos a anúncio no LinkedIn. Neste plano eles vão para Meta e Google porque a simulação precisa de métricas que as ferramentas informam por si só. Se a Titans liberar verba real, vale reavaliar o LinkedIn.

## 4. Alocação por fase (21 dias)

| | Google Search | Meta Ads | Reserva de decisão | Total da fase |
|---|---:|---:|---:|---:|
| **Fase 1 — Aprendizado (dias 1 a 7)** | R$ 210 (≈ R$ 30/dia) | R$ 70 (R$ 10/dia) | — | **R$ 280** |
| **Fase 2 — Ajuste (dias 8 a 14)** | R$ 210 | R$ 70 | R$ 100 | **R$ 380** |
| **Fase 3 — Concentração (dias 15 a 21)** | R$ 180 | R$ 60 | R$ 100 | **R$ 340** |
| **Total** | **R$ 600 (60%)** | **R$ 200 (20%)** | **R$ 200 (20%)** | **R$ 1.000** |

A reserva só é liberada na semana, pela regra R10 da rotina (vai para a plataforma com menor custo por lead qualificado).

## 5. Segmentação

| Item | Google | Meta |
|---|---|---|
| **Geografia** | São Paulo capital e raio de ~200 km [E01]. Não prometer atendimento nacional (E02) | Mesmo raio; excluir fora da área |
| **Público** | Quem pesquisa os termos (palavras-chave abaixo) | Cargos: gerência de produção/fábrica, manutenção, engenharia, segurança do trabalho; setores: metalurgia, autopeças, automotivo, alimentos, plásticos. Conferir no gerenciador o que a plataforma oferece [H] |
| **Horário** | Segunda a sexta, horário comercial `[H]` | Sem restrição inicial |
| **Dispositivo** | Todos; checar a landing no celular | Todos |
| **Estrutura** | 2 grupos de anúncios (diagnóstico; importadas) | 1 campanha, 1 conjunto, 4 anúncios, para não fragmentar R$ 70 em vários conjuntos |

## 6. Campanhas, objetivos e conversões

| Plataforma | Objetivo | Evento de conversão principal | Por quê |
|---|---|---|---|
| Google | Leads (ou tráfego, se a conta não tiver conversão configurada) | `form_submit` (landing) e `click_whatsapp` | Eventos já previstos no site (Etapa 13) |
| Meta | **Tráfego/visualizações da página de destino** na fase 1 | `form_submit` só como métrica, não como otimização | Com R$ 10/dia a plataforma dificilmente junta conversões suficientes para otimizar por lead; a regra geral é que a otimização por conversão precisa de dezenas de eventos por semana [H] (conferir a regra vigente) |

**Nomes e UTM**

| Campo | Padrão | Exemplo |
|---|---|---|
| Campanha | `tnr12_{plataforma}_{objetivo}_{tema}_{AAAAMM}` | `tnr12_google_leads_diagnostico_202612` |
| `utm_source` | `google` ou `meta` | `google` |
| `utm_medium` | `cpc` (Google) ou `paid_social` (Meta) | `paid_social` |
| `utm_campaign` | `diagnostico_nr12` ou `importadas_nr12` | `importadas_nr12` |
| `utm_content` | código do anúncio | `a1`, `a2`, `b1`, `b2`, `g1_rsa`, `g2_rsa` |
| `utm_term` | `{keyword}` (Google) | — |

Destino: `[DOMÍNIO]/adequacao-nr-12/diagnostico?utm_source=…`. A mensagem de WhatsApp leva a origem (ex.: "Vim pelo Google").

## 7. O que precisa existir antes de qualquer uso real

| Requisito | Situação |
|---|---|
| Landing publicada e domínio | Pendente (roadmap cita 404) |
| IDs de GA4 e Pixel | Vazios |
| Banner de cookies | **Subcontagem:** as conversões só são medidas depois de "Aceitar". Compensar com a pergunta "Como conheceu a Titans?" e a mensagem pré-preenchida |
| Política de privacidade | `[PREENCHER]` (bloqueia a publicação) |
| Preço, escopo e prazo do diagnóstico | **Em aberto** (decisão 14). Os anúncios não citam preço |
| Capacidade mensal do responsável técnico | Sem resposta. Sem ela, não impulsionar |
| Aviso de novo lead (webhook/e-mail) | Hoje ninguém é avisado |

## 8. Regra principal do PDF

| Elemento | Definição |
|---|---|
| **Por quê** | A busca concentra a intenção de compra e os concorrentes já estão lá; a inércia exige interromper quem não busca |
| **Para quem** | Personas 1 e 2 (Etapa 5), em SP e ~200 km |
| **Com qual conteúdo** | Diagnóstico NR-12 (inércia) e check-up de máquina importada, com os criativos de `02_criativos/` |
| **Com qual objetivo** | Pedidos de diagnóstico qualificados, depois RFQs |
| **Com qual investimento** | R$ 1.000 simulados: R$ 600 Google, R$ 200 Meta, R$ 200 de reserva |
| **Levando o cliente para onde** | Landing `/adequacao-nr-12/diagnostico` |
| **Resultado esperado** | Leitura **indicativa** de custo por lead qualificado e de qual mensagem e plataforma performa melhor. Não é estimativa de demanda |

## 9. Limites do que a simulação permite dizer

- Não prova H1, H2 nem H3; gera hipóteses e desenho de experimento.
- Com R$ 1.000 reais, a amostra seria pequena: o resultado seria indicativo, não estatisticamente conclusivo.
- Custo por clique e taxas vêm de previsão ou de cenário, não da Titans. Não entram no artigo como resultado de mercado.
