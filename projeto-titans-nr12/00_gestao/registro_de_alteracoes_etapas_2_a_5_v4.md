# Registo de alterações — Etapas 2 a 5 (v4, 10/12/2026)

Este ficheiro regista a revisão das etapas 2, 3, 4 e 5 depois do desenvolvimento das etapas 6 a 16 e da organização final das pastas do projeto.

## Critério de consolidação

As notas oficiais das etapas são os quatro ficheiros abaixo:

- `02_etapas/etapa_02.md` — Pesquisa de mercado.
- `02_etapas/etapa_03.md` — Benchmarking.
- `02_etapas/etapa_04.md` — Transformar competência em produto.
- `02_etapas/etapa_05.md` — Personas B2B.

As versões com nomes descritivos, como `etapa_02_pesquisa_de_mercado.md`, permanecem como versões antigas até à limpeza prevista em `00_gestao/esquema_de_pastas.md`. Elas não devem receber novas alterações nem ser usadas como referência principal.

A revisão preserva a regra de evidência do projeto:

- **[F]** facto com fonte documental.
- **[E]** relato do professor ou da Titans.
- **[H]** hipótese a validar.
- **[S]** simulação exploratória.
- **[C]** resultado de campanha própria.
- **[L]** lacuna de dados.
- **[PREENCHER]** informação que só a Titans pode confirmar.

## Alterações por etapa

| Etapa | Alteração realizada | Motivo e origem | Continuidade no projeto |
|---|---|---|---|
| 2 | O projeto passou a tratar segurança de máquinas e adequação à NR-12 como oferta geral. Máquinas importadas ficaram como campanha e gancho, não como recorte exclusivo. | Decisão 13 em `00_gestao/decisoes.md` e pergunta central atualizada em `01_fundamentacao_academica/hipoteses_de_pesquisa.md`. | `02_etapas/etapa_04.md`, `02_etapas/etapa_06.md`, `08_campanha_e_landing/` e `07_midia_paga/`. |
| 2 | A hipótese H1 foi mantida como hipótese da campanha. O crescimento das importações não é tratado como prova de falta de adequação. | Separação entre evidência de contexto [F21] e evidência de demanda. | `04_dados_e_evidencias/`, simulação exploratória e campanha da Etapa 12. |
| 2 | O raio de atendimento de aproximadamente 200 km do centro de São Paulo foi mantido como filtro de mercado, mídia e funil. | Respostas do professor [E01–E03] e limite operacional [E06]. | `07_midia_paga/`, `09_funil/` e `11_kpis_e_medicao/`. |
| 3 | A Prisma passou a aparecer como sexta referência do benchmarking, sem retirar a Sulfran. | A Prisma é a comparação mais próxima da porta de entrada; a Sulfran continua útil como referência de distribuição e treinamento. A coleta da Prisma ainda está pendente. | `04_dados_e_evidencias/protocolo_coleta_benchmark.md` e `02_etapas/etapa_06.md`. |
| 3 | A Titans foi colocada na mesma régua dos concorrentes. A análise separa afirmação, prova encontrada e prova que ainda deve ser obtida. | Matriz diferencial × prova em `04_dados_e_evidencias/matriz_diferencial_prova.md`. | Site, conteúdo, mídia e apresentação comercial. |
| 3 | O diagnóstico da Titans foi descrito como modelo híbrido, diferente do diagnóstico gratuito atribuído à Prisma. | Relato [E08]. O preço e os critérios comerciais continuam pendentes na decisão 14. | Landing, teste de oferta e funil não devem publicar preço antes da decisão da Titans. |
| 4 | A escada de valor foi preservada: diagnóstico, apreciação de risco, projeto, adequação, validação/documentação e pacote completo. | A escada organiza a oferta e permite ligar a pesquisa à conversão. | `02_etapas/etapa_06.md`, `08_campanha_e_landing/`, `09_funil/` e `10_apresentacao_comercial/`. |
| 4 | O Check-up NR-12 para Máquina Importada foi fixado como campanha dentro do degrau de diagnóstico. | Decisão 13. A hipótese H1 não transforma o check-up em produto exclusivo. | `06_conteudo_e_criativos/`, `07_midia_paga/` e `08_campanha_e_landing/`. |
| 4 | A decisão sobre preço, escopo final e prazo do diagnóstico foi marcada como aberta. | Decisão 14. O relato de aproximadamente R$ 200 é referência [E08], não tabela pública. | Os criativos e a landing mantêm `[PREENCHER]` ou omitem preço e prazo. |
| 4 | A frase de posicionamento, os argumentos permitidos e os argumentos proibidos foram mantidos como regra para todo o repositório. | Evita promessas sem fonte, números de multa não validados, redução percentual de acidentes, atendimento nacional e credenciais não comprovadas. | `06_conteudo_e_criativos/`, `07_midia_paga/`, `08_campanha_e_landing/` e `10_apresentacao_comercial/`. |
| 5 | As três personas foram mantidas como hipóteses de comunicação: técnica, decisora e compras. | O professor confirmou o canal de indicação [E16], mas ainda não confirmou quem pede o orçamento. | Conteúdo, landing, funil, proposta e KPIs. |
| 5 | A persona de importador/revendedor não foi criada. | Não existe evidência de que esse perfil faça parte dos clientes atuais. | Máquinas importadas permanecem como contexto da campanha, não como persona obrigatória. |
| 5 | O roteiro de validação foi substituído por quatro frentes: conversas curtas, pesquisa anónima, simulação e perguntas ao professor. | A entrevista de compradores de máquinas importadas foi considerada inviável como plano principal [E13]. | `04_dados_e_evidencias/entrevistas_personas.md` e `04_dados_e_evidencias/simulacao_exploratoria/`. |
| 5 | O funil foi ligado às personas sem tratar canais digitais como factos comprovados. | Google, LinkedIn, YouTube, eventos e RFQ são hipóteses a testar; a indicação é o canal atual conhecido. | `09_funil/`, `10_apresentacao_comercial/` e `11_kpis_e_medicao/`. |

## Mapa das dependências por pasta

| Pasta | Como as etapas 2–5 são usadas |
|---|---|
| `00_gestao/` | Decisões, fontes, perguntas, matriz de entregáveis e este registo controlam o que pode ser afirmado. |
| `01_fundamentacao_academica/` | A pergunta central e H1–H6 incorporam a oferta geral e o papel de campanha das máquinas importadas. |
| `02_etapas/` | Contém as notas oficiais das 16 etapas. As etapas 2–5 alimentam o site, conteúdo, campanha, vendas e medição. |
| `03_artigo/` | A pesquisa, o benchmarking, o produto e as personas formam a base do argumento do artigo. |
| `04_dados_e_evidencias/` | Guarda entrevistas, protocolo de benchmarking, matriz de prova, dados validados e simulações. |
| `05_prompts_ferramentas/` | Recebe os prompts e resultados do protótipo do site, derivados do posicionamento e das personas. |
| `06_conteudo_e_criativos/` | Usa as mensagens de diagnóstico, risco, inércia e máquinas importadas, sempre com a classificação correta. |
| `07_midia_paga/` | Usa o raio geográfico, as personas, o diagnóstico e as mensagens da Etapa 4. Os R$ 1.000 são simulação [S]. |
| `08_campanha_e_landing/` | Organiza a campanha única de diagnóstico e o teste das mensagens de inércia e importadas. |
| `09_funil/` | Define qualificação, diagnóstico, RFQ, proposta e pedido, limitado pela capacidade de um responsável técnico. |
| `10_apresentacao_comercial/` | Converte a escada de valor e a matriz de objeções em material de venda. |
| `11_kpis_e_medicao/` | Mede impressões, cliques, formulários, leads qualificados, RFQs, propostas e pedidos. |
| `12_entrega_final/` | Consolida os 26 entregáveis e verifica se as etapas 2–5 estão coerentes com as etapas posteriores. |

## Decisões que ficam fechadas

1. A oferta principal é segurança de máquinas e adequação à NR-12.
2. Máquinas importadas são campanha e gancho, não recorte exclusivo.
3. O diagnóstico é a porta de entrada da escada de valor.
4. O atendimento deve respeitar São Paulo e o raio aproximado de 200 km, salvo projetos de faturamento expressivo.
5. As personas são hipóteses até que as frentes de validação sejam preenchidas.
6. A indicação é o canal atual conhecido. Os canais digitais precisam de teste.
7. Simulações [S] e previsões de ferramentas não podem ser apresentadas como campanhas reais [C].

## Pendências que atravessam as quatro etapas

- [ ] Completar Comex Stat, volume de busca e estimativa TAM/SAM/SOM.
- [ ] Atualizar o benchmarking da Prisma, da Titans e das avaliações públicas pelo protocolo.
- [ ] Obter Lattes, CREA, exemplo de ART e autorização para os casos de risco resolvido.
- [ ] Confirmar escopo real, prazo, capacidade mensal e limites de subcontratação da Titans.
- [ ] Definir preço, regra de isenção e entregáveis finais do diagnóstico.
- [ ] Executar conversas, pesquisa anónima e rodadas da simulação de personas.
- [ ] Confirmar quem pede e quem aprova os orçamentos dos clientes atuais.
- [ ] Rever a cópia de todas as pastas de execução depois dessas respostas.
- [ ] Mover ou arquivar a pasta interna duplicada depois da conferência dos ficheiros exclusivos.

## Regra de manutenção

Qualquer alteração futura nas etapas 2–5 deve ser feita primeiro nos quatro ficheiros canónicos e depois refletida, quando necessário, nos ficheiros de conteúdo, campanha, funil, vendas e KPIs. Nenhum número novo deve entrar sem registo em `00_gestao/fontes_e_validacao.md`.
