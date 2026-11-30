# Google Search — anúncios responsivos (RSA)

**Status:** v1 (30/11/2026) · **Etapa:** 11 · Pronto para configurar; aprovar o texto técnico com o Leandro antes de qualquer uso real.
Limites do Google: título até 30 caracteres, descrição até 90. Contagem conferida por script.

## Regras de texto (herdadas da Etapa 4, seção 6)
Não usar: preço ou "gratuito" (decisão 14), valor de multa, prazo de jan/2025, "95%", "mestres e doutores", "atendemos todo o Brasil", "case de sucesso", "garantia". Região sempre "SP e região".

## Estrutura
| Item | Definição |
|---|---|
| Campanha | `tnr12_google_leads_diagnostico_202612` (Rede de Pesquisa, sem Rede de Display) |
| Localização | São Paulo capital e raio de ~200 km (conferir o relatório de localização do Google Ads) |
| Correspondência | **Frase e exata.** Sem correspondência ampla (verba pequena) |
| Lances | Cliques manuais ou maximizar cliques com teto de CPC na fase 1; trocar por conversões só com volume (`[H]`) |
| URL final | `[DOMÍNIO]/adequacao-nr-12/diagnostico?utm_source=google&utm_medium=cpc&utm_campaign=diagnostico_nr12&utm_content=g1_rsa&utm_term={keyword}` |
| Extensões | Ligação (WhatsApp `[PREENCHER]`), snippet "Serviços: Diagnóstico, Apreciação de risco, Projeto, Adequação, Validação, Laudo com ART" |

## Grupo 1 — Diagnóstico NR-12 (código `g1_rsa`)
**Palavras-chave:** [diagnóstico nr12], "diagnóstico nr-12", [adequação nr12], "adequação nr 12 de máquinas", "empresa de adequação nr12", "laudo nr12 com art", "apreciação de risco de máquinas", "adequação nr12 de prensa", "adequação nr12 de dobradeira", "adequação nr12 de injetora"

### Títulos (15)
| # | Texto | Caracteres |
|---|---|---|
| 1 | Diagnóstico NR-12 de Máquinas | 29/30 |
| 2 | Adequação NR-12 com Engenharia | 30/30 |
| 3 | Laudo NR-12 com ART | 19/30 |
| 4 | Do Diagnóstico ao Laudo | 23/30 |
| 5 | Responsável Técnico com ART | 27/30 |
| 6 | Análise de Risco de Máquinas | 28/30 |
| 7 | Atendimento em SP e Região | 26/30 |
| 8 | Solicite um Diagnóstico NR-12 | 29/30 |
| 9 | Máquina Avaliada e Documentada | 30/30 |
| 10 | Titans Engenharia | 17/30 |
| 11 | Risco Conhecido? Comece Aqui | 28/30 |
| 12 | Projeto, Adequação, Validação | 29/30 |
| 13 | NR-12 Tratada Como Engenharia | 29/30 |
| 14 | Fale com Nossa Engenharia | 25/30 |
| 15 | Envie sua RFQ de NR-12 | 22/30 |

### Descrições (4)
| # | Texto | Caracteres |
|---|---|---|
| 1 | Inventário, apreciação de risco, projeto, adequação e laudo com ART em um só fluxo. | 83/90 |
| 2 | Descubra o que está fora da NR-12 e o que priorizar antes de decidir o investimento. | 84/90 |
| 3 | Engenharia de segurança de máquinas em São Paulo e região. Solicite um diagnóstico NR-12. | 89/90 |
| 4 | Validação conforme ISO 13849 e documentação técnica com responsável técnico habilitado. | 87/90 |

## Grupo 2 — Máquina importada (código `g2_rsa`)
URL final com `utm_campaign=importadas_nr12&utm_content=g2_rsa`.
**Palavras-chave:** "adequação nr12 de máquina importada", "máquina importada nr12", "máquina chinesa nr12", "nr12 máquina importada", "adequar máquina importada"

### Títulos (15)
| # | Texto | Caracteres |
|---|---|---|
| 1 | NR-12 em Máquina Importada | 26/30 |
| 2 | Check-up de Máquina Importada | 29/30 |
| 3 | Confira Antes de Ligar | 22/30 |
| 4 | Manual e Esquema em Português? | 30/30 |
| 5 | Comando de Segurança Avaliado | 29/30 |
| 6 | Adequação de Máquina Importada | 30/30 |
| 7 | Solicite o Check-up NR-12 | 25/30 |
| 8 | A NR-12 Vale Para Importadas | 28/30 |
| 9 | Diagnóstico NR-12 de Máquinas | 29/30 |
| 10 | Atendimento em SP e Região | 26/30 |
| 11 | Responsável Técnico com ART | 27/30 |
| 12 | Laudo NR-12 com ART | 19/30 |
| 13 | Titans Engenharia | 17/30 |
| 14 | Envie sua RFQ de NR-12 | 22/30 |
| 15 | Engenharia de Segurança | 23/30 |

### Descrições (4)
| # | Texto | Caracteres |
|---|---|---|
| 1 | A NR-12 vale também para máquina importada. Verifique documentação e comando de segurança. | 90/90 |
| 2 | Check-up antes de operar: análise documental, inspeção e lista de não conformidades. | 84/90 |
| 3 | Esquema ilegível ou manual fora do português? A Titans avalia e propõe a adequação. | 83/90 |
| 4 | Engenharia com responsável técnico e ART. Atendimento em São Paulo e região. | 76/90 |

## Palavras-chave negativas (nível da campanha, correspondência de frase)
curso, treinamento, o que é, norma, prova, apostila, certificado, vaga, emprego, download, pdf, resumo, multa, gratuito, grátis, modelo, exemplo, nr 10, nr 35, laudo ergonômico, salário

Observação: "gratuito" e "grátis" ficam como negativas **enquanto o preço do diagnóstico estiver em aberto**. Se a Titans decidir pelo diagnóstico gratuito, revisar.

## Onde cada palavra-chave vem
`04_dados_e_evidencias/seo_palavras_chave.md`: prioridade **Alta** e **Média** de intenção comercial. As de intenção informativa (o que é, norma, curso, treinamento) ficaram fora de propósito: atraem quem não compra adequação.

## Pendências
- [ ] Volumes e CPC reais (Keyword Planner), registrar em `04_simulacao/previsao_ferramentas.md`
- [ ] Leandro revisa os dois grupos
- [ ] Confirmar o número do WhatsApp e a landing publicada
