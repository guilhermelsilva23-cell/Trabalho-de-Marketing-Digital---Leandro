# Etapa 1 — Entender o Produto/Serviço
## Descrição Técnica e Comercial da Solução **Titans NR-12 — Segurança de Máquinas como Engenharia**

**Projeto Aplicado — Marketing Digital Titans | Grupo 4: NR-12**
**Entregáveis do PDF:** 01 (Descrição técnica da solução) e 02 (Descrição comercial da solução)
**Versão:** v3 — 08/12/2026 (revisão de precisão da v2; não reescreve o fluxo, corrige o que não batia com as decisões e as evidências)
**Status:** **Parcial — desenvolvida, pendente de validação técnica (Leandro/engenheiro da Titans) e de confirmação comercial da Titans.**
**Escopo:** oferta principal = **segurança de máquinas e adequação à NR-12** (decisão nº 2). **Máquinas importadas são um segmento e gancho de campanha dentro dessa oferta, não o recorte exclusivo** (decisão nº 13, fechada em 30/11/2026). Retrofit e automação seguem estacionados.

**Legenda de marcadores**
- `[F#]` fato com fonte em `00_gestao/fontes_e_validacao.md`
- `[E##]` relato do especialista (códigos em `04_dados_e_evidencias/entrevista_professor_leandro.md`); **não é dado de mercado nem capacidade comprovada**
- `[P]` proposta de serviço do grupo (desenho do que a Titans *poderia* oferecer)
- `[H]` hipótese · `[L]` lacuna de dado
- `[CONFIRMAR]` só a Titans pode confirmar · `[VERIFICAR NORMA]` conferir no texto consolidado · `[REVISÃO TÉCNICA]` conferir com o Leandro ou engenheiro da Titans

---

## 0. Como ler este documento: quatro níveis que não se misturam

A v2 misturava os quatro níveis abaixo, e o leitor podia entender que tudo era capacidade comprovada da Titans. A partir da v3, cada afirmação pertence a **um** nível, e a redação segue a regra da última coluna.

| Nível | O que é | Exemplo neste documento | Como escrever |
|---|---|---|---|
| **1. Requisito normativo** | O que a norma ou a lei exige, com fonte | "A NR-12 se aplica a máquinas novas e usadas" `[F3][F10]` | Afirmativa, com fonte |
| **2. Capacidade relatada pela Titans** | O que o Leandro disse em entrevista | Já adequou máquina importada, com IHM e CLP de segurança separados `[E10]` | "Segundo relato do responsável técnico `[E##]`" |
| **3. Proposta do grupo** | O fluxo e a oferta que o grupo desenhou | Fluxo de seis fases, escada de valor | "A proposta de serviço prevê…", `[P]` |
| **4. Hipótese de mercado** | O que ainda não tem dado | Demanda por adequação em máquinas importadas | `[H]`, nunca como fato |

**Capacidade comprovada** (documento, ART anonimizada, caso autorizado, Lattes/CREA) **ainda não existe no repositório.** Até existir, nenhuma frase deste documento diz "a Titans entrega X" como fato.

---

## 1. Resumo executivo

A NR-12 define as medidas de proteção obrigatórias para quem projeta, fabrica, importa, instala, opera e mantém máquinas e equipamentos `[F3][F10]`. Muitas empresas tratam o tema como papelada (um laudo), e a **proposta do grupo** é apresentá-lo como o que ele é: um projeto de engenharia que altera a máquina, o comando elétrico e a rotina de operação `[P]`.

A **proposta de serviço Titans NR-12** `[P]` organiza essa obrigação em um fluxo único:

> **Diagnóstico → Análise de risco → Projeto → Adequação → Validação → Documentação**

O fluxo é a proposta do grupo. O que a Titans já executa em cada fase está na seção 4; o que ainda depende de confirmação está marcado.

---

## 2. Contexto normativo (nível 1: requisito)

| Ponto | O que se confirmou | Como usar |
|---|---|---|
| Alcance | A norma se aplica a máquinas **novas e usadas** (12.1.2) `[F3][F10]` | "A norma vale também para máquina nova ou importada" |
| Exceções | Máquina certificada pelo Inmetro com requisitos de segurança atendidos e máquina exclusivamente para exportação não se sujeitam à norma (12.1.3 e 12.1.4 "f") `[F10]` | **O diagnóstico começa por esse enquadramento**, para não vender adequação onde não há obrigação |
| Importação | É proibida a importação, comercialização, locação e exposição de máquina que não atenda à NR-12 (12.15.2) `[F10]` | Base do gancho de campanha de importadas |
| Texto vigente | Texto geral renovado pela Portaria SEPRT nº 916/2019 `[F3][F4]` | Citar sempre o texto consolidado vigente |
| Normas posteriores | Não é obrigatório observar normas técnicas publicadas depois da fabricação, importação ou adequação, desde que se atenda à NR-12 vigente (12.1.9.2) `[F3][F10]` | O diagnóstico mede a máquina contra a NR-12, não contra o "estado da arte". Item lido no texto em 12/11/2026 (relatório de validação) |
| Comando de segurança | Máquinas nacionais ou importadas projetadas conforme ABNT NBR ISO 13849 (partes 1 e 2) são consideradas conformes quanto às partes de comando relacionadas à segurança (12.1.11) `[F3][F10]` | O caminho técnico existe; o que se precisa comprovar é o desempenho do sistema de segurança `[REVISÃO TÉCNICA]` |
| Manual e inscrições | Manual e inscrições em português (12.13.2 e 12.12.4); projeto do sistema de segurança em português pode ser exigido (12.5.17) `[F10]`. NBR 16746 trata do manual de máquinas fabricadas a partir de 2019 `[F4][F7]` | **Não** afirmar que toda máquina importada sem manual em português está irregular. Escrever: "o diagnóstico verifica documentação, instruções e requisitos de idioma aplicáveis ao equipamento e ao seu ano de fabricação ou importação" `[VERIFICAR NORMA]` (âmbito temporal da NBR 16746) |
| Responsabilidade técnica | Os sistemas de segurança devem estar sob responsabilidade técnica de profissional legalmente habilitado (12.5.2 "b") `[F10]`. Para máquina nova, a ABIMAQ informa que a norma não exige laudo do fabricante nem ART, mas recomenda declaração de conformidade `[F7]` | Dizer "responsabilidade técnica conforme o escopo contratado, com ART quando aplicável". Ver seção 8 |
| ME/MEI | Não há isenção geral na NR-12; há tratamentos pontuais (12.13.5.3 e 12.16.3.1) `[F10]` | Não prometer isenção nem tratar o MEI como fora da norma |
| Penalidades | A NR-28 prevê reajuste anual dos valores (28.3.3, incluído pela Portaria MTE nº 104/2026). A atualização das tabelas de infração que inclui a NR-12 consta da Portaria MTE nº 1.758/2026, de 30/09/2026 `[F8][F19]` | **Não citar faixa de valores** sem conferir a tabela vigente (Anexo I da NR-28) `[L]` |
| Normas chinesas | Existem normas técnicas chinesas de segurança de máquinas, muitas equivalentes a ISO/IEC. Isso **não garante** o atendimento aos requisitos brasileiros nem manual e inscrições em português `[F20][F10]` | Substitui a frase proibida "a China não tem norma" |

### Afirmações do rascunho original que **não devem ser usadas**

| Afirmação | Motivo |
|---|---|
| "Prazo encerrado em 02/01/2025" como regra geral | A Portaria MTE nº 224/2024 trata do Anexo X (calçados) `[F1]` |
| "Portaria 344/2024 incentiva digitalização" | Ela altera glossário da NR-01 `[F2]` |
| "612 mil acidentes em 2023" | 612,9 mil é de **2022** `[F5]` |
| "Redução de 95% de acidentes com cortinas de luz" | Sem fonte; só volta com case próprio da Titans |
| "Multas de R$ 670 a R$ 134.000" | R$ 134 mil removido, sem fonte; valores só após conferir a tabela vigente |
| "A Portaria 104/2026 inclui a NR-12" | Quem inclui a NR-12 é a 1.758/2026 `[F19]` |
| "A China não tem norma de segurança de máquinas" | Existem normas chinesas `[F20]` |
| Velocidades de aproximação da ISO 13855 | A validar na norma original; fora do texto |

---

## 3. As 9 perguntas do PDF

| Pergunta | Resposta | Nível |
|---|---|---|
| **O que é?** | Proposta de serviço de engenharia de segurança de máquinas: levantar a máquina, avaliar o risco, projetar e implantar proteções e comandos de segurança, validar o desempenho e emitir documentação técnica com responsabilidade profissional | `[P]` |
| **Como funciona?** | Seis fases encadeadas, cada uma com entrada, saída e **status de capacidade** (seção 4) | `[P]` |
| **Para que serve?** | Reduzir o risco para quem opera a máquina e verificar se ela está em conformidade com a NR-12. Para a empresa, apoiar a decisão de investimento com riscos priorizados. Produtividade é consequência possível, não promessa | `[P]` |
| **Quais problemas resolve?** | *Legal:* dúvida sobre conformidade. *Segurança:* pontos de esmagamento, corte, choque e projeção sem proteção. *Operacional:* paradas por proteções mal integradas. *Documental:* falta de apreciação de risco, manual e laudo. *Financeiro:* categorias de **impacto potencial** (multa, interdição, afastamento, acidente), **sem cálculo ainda** (seção 11) | `[P]` + `[F]` nas categorias |
| **Quais tecnologias estão envolvidas?** | Seção 5 | `[P]` e `[E]` |
| **Quais aplicações industriais existem?** | Seção 6: três aplicações sustentadas pela experiência relatada; o restante é ilustrativo | `[E]` e `[H]` |
| **Quais resultados podem ser obtidos?** | Seção 7: entregáveis controláveis, benefícios esperados e resultados que não se prometem | `[P]` |
| **Quais são as limitações?** | Seção 8 | `[F]`, `[E]`, `[P]` |
| **O que a Titans precisa dominar?** | Seção 9, com o que já foi relatado e o que falta confirmar | `[E]`, `[CONFIRMAR]` |

---

## 4. Como funciona: o fluxo em seis fases (proposta de serviço `[P]`)

```
DIAGNÓSTICO → ANÁLISE DE RISCO → PROJETO → ADEQUAÇÃO → VALIDAÇÃO → DOCUMENTAÇÃO
```

O fluxo é a **proposta do grupo**. A coluna de status mostra o que o Leandro já relatou executar e o que falta confirmar. Nenhuma fase vira "a Titans entrega" até a confirmação.

| Fase | O que acontece (proposta) | Entrada | Saída | Status de capacidade |
|---|---|---|---|---|
| **1. Diagnóstico** | Enquadramento (a máquina está no alcance da norma?); inventário; zonas de perigo; checagem de documentação existente | Máquinas, manuais, esquemas elétricos | Inventário e lista de não conformidades | **Relatada:** visita/diagnóstico existe `[E08]`. **Confirmar:** escopo e entregável do diagnóstico |
| **2. Análise de risco** | Apreciação conforme ABNT NBR ISO 12100; priorização por criticidade; definição do PLr requerido | Inventário, ciclo, formas de acesso | Apreciação de risco; PLr por função | **`[CONFIRMAR]`:** método usado (HRN, ISO/TR 14121-2 são exemplos, não confirmados) `[REVISÃO TÉCNICA]` |
| **3. Projeto** | Proteções, sensores, relés/CLPs de segurança, intertravamentos, parada de emergência; projeto elétrico (diálogo com NR-10) | Apreciação de risco | Projeto mecânico e elétrico de segurança | **Relatada em parte:** grade, sensor, botão, painel elétrico e automação em adequação de serra `[E09]`; IHM e CLP de segurança separados em máquina importada `[E10]`. **Confirmar:** projeto formal |
| **4. Adequação** | Instalação e integração das medidas | Projeto aprovado e janela de parada | Máquina adequada fisicamente | **Relatada em parte** `[E09][E10]`. **Confirmar:** o que é executado internamente e o que é subcontratado |
| **5. Validação** | Verificação do desempenho do sistema de segurança (ABNT NBR ISO 13849-2), inclusive análise de falhas | Máquina adequada | Relatório de validação | **`[CONFIRMAR]`:** se e como a validação é feita `[REVISÃO TÉCNICA]` |
| **6. Documentação** | Documentos técnicos conforme o escopo contratado (laudo, apreciação de risco, manual, registros de capacitação), com responsabilidade profissional e ART quando aplicável | Resultados das fases anteriores | Pacote documental | **Relatada em parte:** ART, assinatura no CREA e relatório `[E09]`. **Confirmar:** laudo, manual e capacitação |

**Por que a análise de risco é o centro da proposta:** máquinas aparentemente iguais podem exigir soluções diferentes conforme layout, forma de acesso e frequência de uso. Por isso a proposta não é de prateleira `[P]`.

**Por que não basta comprar o dispositivo:** escolha ou ligação incorreta de um relé de segurança pode anular a função de segurança. É preciso projeto e integração. `[REVISÃO TÉCNICA]` antes de qualquer uso público (ver `fontes_e_validacao_ACRESCIMO_16-11-2026.md`).

**Sobre "atinge a categoria definida":** a adequação física não garante, por si só, o nível de desempenho. Isso depende do projeto da função de segurança e da **validação** (fase 5). A v2 simplificava esse ponto.

---

## 5. Tecnologias envolvidas

### 5.1 Tecnologias da solução

| Grupo | Itens | Papel | Domínio da Titans |
|---|---|---|---|
| **Proteções físicas** | Fixas (enclausuramento) e móveis com intertravamento | Impedem o acesso à zona de perigo | Indício: fotos de proteção e porta com intertravamento no site `[S1]`; `[CONFIRMAR]` |
| **Dispositivos de detecção** | Cortinas de luz, scanners, barreiras ópticas, tapetes, sensores | Detectam presença e acionam a parada | Sensor relatado `[E09]`; demais `[CONFIRMAR]` |
| **Intertravamentos** | Chaves mecânicas, magnéticas ou codificadas | Mantêm a proteção fechada até a parada | `[CONFIRMAR]` |
| **Comando de segurança** | Relés de segurança, CLPs de segurança, módulos de monitoração | Executam a parada segura | CLP de segurança separado da IHM, em máquina importada `[E10]`; demais `[CONFIRMAR]` |
| **Parada de emergência e bimanual** | Botões e comandos bimanuais | Medida auxiliar; **não substitui** proteções adequadas | Botão relatado `[E09]`; bimanual aparece em foto do site `[S1]` |
| **Projeto elétrico** | Painéis, circuitos de comando, diálogo com NR-10 | Evitam choque, incêndio e falha de comando | Painel elétrico relatado `[E09]` |
| **Adequação mecânica** | Grades, enclausuramentos, distâncias, eliminação de pontos de esmagamento | Reduzem o risco na fonte | Grade relatada `[E09]` |

`[CONFIRMAR]` o que é feito internamente e o que é subcontratado (fabricação de proteções, montagem de painéis, calibração).

### 5.2 Referências normativas e técnicas (classificação)

| Referência | Natureza | Observação |
|---|---|---|
| NR-12 | **Norma regulamentadora obrigatória** | Base legal `[F10]` |
| NR-10 | **Norma regulamentadora obrigatória** | Instalações elétricas |
| ABNT NBR ISO 12100 | Norma técnica de referência | Apreciação de risco; a NR-12 remete a ela `[REVISÃO TÉCNICA]` |
| ABNT NBR ISO 13849-1 e -2 | Norma técnica de referência | PL/PLr e validação; ver 12.1.11 `[F10]` |
| ISO/TR 14121-2 e HRN | **Método ou guia de avaliação, não obrigatório** | Só citar se a Titans confirmar que usa `[CONFIRMAR]` |
| ISO 13855 | Norma técnica de referência | **Sem uso** até conferir a norma original `[L]` |
| IEC 61496 | Norma técnica de referência | Dispositivos sensíveis `[REVISÃO TÉCNICA]` |
| NBR 16746 | Norma técnica de referência | Manual; âmbito temporal `[VERIFICAR NORMA]` |
| ISO 10218 e ISO/TS 15066 | Referência complementar | Só para células robotizadas e cobots |

`[REVISÃO TÉCNICA]` Leandro ou engenheiro da Titans confirma: a lista de normas, a terminologia PLr/PL, se HRN será usado de fato, e remove o que a Titans não consegue sustentar.

---

## 6. Aplicações industriais

A v2 listava sete tipos de máquina como "prioridade de mercado". A experiência **relatada** sustenta só três; o restante é ilustrativo. A priorização por setor (notas C1 a C5) continua **hipótese** na Etapa 2, seção 3, e deve ser lida junto com o filtro geográfico de ~200 km `[E01]`.

| Grupo | Aplicações | Base | Uso |
|---|---|---|---|
| **A. Sustentadas por relato** | (1) máquinas antigas, em clientes de custo baixo `[E03]`; (2) máquinas importadas, inclusive chinesas, já adequadas `[E04][E10]`; (3) serra de corte de perfil extrudado, em andamento `[E04]` | Relato do especialista; documentos e autorização ainda pendentes | Prioridade provisória, sujeita a confirmação |
| **B. Gancho de campanha** | Máquina importada, nova ou usada, **ainda sem prova de demanda** | `[H]` com apoio de contexto `[F21]`; item 12.15.2 `[F10]` | Campanha dentro da oferta geral (decisão 13) |
| **C. Ilustrativas** | Prensas, dobradeiras, guilhotinas, injetoras, embaladoras, esteiras, células de soldagem, células robotizadas e cobots, AGVs e transelevadores | Conhecimento técnico do grupo, sem evidência de experiência da Titans | Exemplos de risco em conteúdo; **não** são prioridade comercial |

---

## 7. Resultados, benefícios e o que não se promete

A v2 misturava entregável com consequência. Aqui ficam separados.

### 7.1 Entregáveis controlados pela Titans (conforme o escopo contratado) `[P]`

1. Inventário e lista de não conformidades (fase 1).
2. Apreciação de risco documentada (fase 2) `[CONFIRMAR]`.
3. Projeto de segurança mecânico e elétrico (fase 3).
4. Medidas implantadas na máquina (fase 4).
5. Relatório de validação do sistema de segurança (fase 5) `[CONFIRMAR]`.
6. Pacote documental com responsabilidade profissional (fase 6): laudo, manual e registros de capacitação conforme o escopo `[CONFIRMAR]`.

### 7.2 Benefícios esperados (consequências possíveis, não garantidas)

- Riscos priorizados por criticidade, para decidir o investimento com critério.
- Menor exposição a autuação e interdição.
- Máquina avaliada e documentada, dentro do escopo executado e validado.
- Operação com proteções integradas, quando bem projetadas.

### 7.3 Resultados que **não** podem ser prometidos

- Redução percentual de acidentes, "zero multa" ou "100% de conformidade garantida".
- Aprovação em fiscalização: a Titans não controla a fiscalização.
- "Máquina protegida" como estado absoluto: o resultado vale para o escopo executado, validado e nas condições de operação documentadas.
- Prazo fixo e atendimento nacional (raio ~200 km `[E01][E02]`).

**Promessa comercial provisória:** *"Máquina avaliada, protegida e documentada, dentro do escopo contratado."* `[P]`

---

## 8. Limitações da solução

| Tipo | Limitação | Consequência | Tratamento previsto |
|---|---|---|---|
| **Técnica** | Máquina sem documentação técnica | Exige reconstituição de esquema e manual | Incluir no diagnóstico e na estimativa |
| **Técnica** | Máquina importada com comando de segurança não verificável (esquema em mandarim, sem código-fonte do CLP `[E10]`) | Pode exigir substituição do comando ou arquitetura separada | Análise documental e inspeção antes da proposta |
| **Técnica** | Máquina fora do alcance da norma (Inmetro, só exportação) `[F10]` | Não há obrigação a adequar | Enquadramento no início do diagnóstico |
| **Comercial** | Raio de ~200 km do centro de SP `[E01][E02]` | Fora dele, só projeto de faturamento expressivo | Geosegmentação; não prometer atendimento nacional |
| **Comercial** | Um único responsável técnico assina `[E06]` | Gargalo de capacidade se a campanha funcionar | Medir antes de escalar; limite de projetos por mês `[L]` |
| **Comercial** | Clientes em modelo de custo baixo `[E03]` | Sensibilidade alta a preço | Escada de valor por degrau (Etapa 4) |
| **Responsabilidade do cliente** | Parada de produção para a adequação | Adequação exige janela de parada | Planejar parada programada com o cliente |
| **Responsabilidade do cliente** | Operação e manutenção posteriores à entrega | O sistema precisa ser mantido e usado como projetado | Manual e capacitação, conforme o escopo |
| **Externa** | Fiscalização fora do controle da Titans | Sem garantia de ausência de autuação | Linguagem de comunicação cuidadosa |
| **Escopo** | Retrofit funcional, peças fora do projeto, treinamento de operação além do exigido | Fora do escopo da NR-12 | Cláusula "não inclui" na proposta `[CONFIRMAR]` |

---

## 9. O que a Titans precisa dominar

| # | Competência | Situação |
|---|---|---|
| 1 | Apreciação de risco (ISO 12100) e método de classificação | `[CONFIRMAR]` método usado |
| 2 | Determinação do PLr e verificação do PL (ISO 13849-1 e -2) | `[CONFIRMAR]` `[REVISÃO TÉCNICA]` |
| 3 | Projeto elétrico e de comando de segurança (NR-10) | Parcialmente relatada `[E09]` |
| 4 | Seleção e integração de dispositivos de segurança | Parcialmente relatada `[E09][E10]` |
| 5 | Adequação mecânica | Parcialmente relatada `[E09]` |
| 6 | Emissão de documentos com responsabilidade profissional | Relatada: ART e assinatura no CREA `[E09]`; registro profissional **sem resposta** `[E18]` |
| 7 | Gestão de projeto com parada programada | `[CONFIRMAR]` |
| 8 | Capacitação de operadores e manutenção | `[CONFIRMAR]` |
| 9 | Relacionamento comercial: diagnóstico claro, proposta comparável, RFQ | Em construção (Etapas 4, 5 e 14) |

---

## 10. Descrição técnica da solução (Entregável 01)

> A **proposta de serviço Titans NR-12** é um serviço de engenharia de segurança de máquinas e equipamentos industriais, estruturado em seis fases: diagnóstico, análise de risco, projeto, adequação, validação e documentação. O diagnóstico começa pelo enquadramento da máquina no alcance da NR-12 e segue com o inventário, a identificação de perigos e a lista de não conformidades. A análise de risco prevê a apreciação conforme a ABNT NBR ISO 12100 e a definição do nível de desempenho requerido (PLr) das funções de segurança. O projeto especifica as medidas de proteção, como proteções fixas e móveis intertravadas, dispositivos sensíveis, chaves de segurança, relés ou CLPs de segurança, paradas de emergência e circuitos de comando. A adequação implanta essas medidas, e a validação verifica o desempenho dos circuitos de segurança, tendo como referência a ABNT NBR ISO 13849-2. A documentação técnica (apreciação de risco, laudo, manual e registros de capacitação) é emitida conforme o escopo contratado, com responsabilidade profissional e ART quando aplicável. O serviço se aplica a máquinas nacionais e importadas, novas e usadas, depois de verificado o enquadramento na norma.
>
> `[CONFIRMAR]` fases 2, 5 e 6 e o que é executado internamente. `[REVISÃO TÉCNICA]` terminologia e normas.

---

## 11. Descrição comercial da solução (Entregável 02)

> A Titans propõe tratar a NR-12 como **engenharia**, e não como papelada. Em vez de entregar apenas um laudo, a proposta conduz o cliente do diagnóstico da máquina até a documentação final, sob a responsabilidade técnica de um profissional habilitado, **com ART quando aplicável** `[CONFIRMAR: escopo e profissional]`. O cliente passa a ver o que está fora de conformidade, o que fazer primeiro e com qual prioridade, para decidir o investimento com os riscos priorizados.
>
> A porta de entrada é um **diagnóstico de baixo atrito** (enquadramento, inventário e triagem de risco), que permite conhecer a Titans antes de contratar o projeto completo. Preço, escopo e prazo do diagnóstico estão **em aberto** (decisão 14): nenhum material público cita preço ou "gratuito".
>
> Como campanha dentro da mesma oferta, para empresas que importam máquinas, o diagnóstico verifica o enquadramento e a documentação do equipamento **antes da entrada em produção**.

### 11.1 Responsável técnico (formulação condicional)

O relato é de **um** responsável técnico: engenheiro, mestre, doutor, pós-graduado em Engenharia de Segurança do Trabalho `[E06]`. Até receber Lattes, consulta ao CREA e exemplo de ART anonimizada, usar "responsabilidade técnica conforme o escopo contratado". **Não** usar "equipe de mestres e doutores" nem "laudo com ART" como afirmação categórica `[E18]`.

### 11.2 Proposta de valor (provisória) `[P]`

**Da máquina em risco à máquina avaliada e documentada, em um só fluxo de engenharia.**

### 11.3 Matriz de mensagens

| Dimensão | Mensagem |
|---|---|
| **Racional** | Um fluxo e um responsável técnico organizam diagnóstico, projeto, implantação, validação e documentação, conforme o escopo |
| **Técnica** | Apreciação de risco com referência à ISO 12100; desempenho do sistema de segurança com referência à ISO 13849 `[REVISÃO TÉCNICA]` |
| **Emocional** | "Não é papelada, é proteger quem opera a máquina." Apoio: cerca de 15% dos acidentes de 2012 a 2022 vieram de máquinas e equipamentos `[F5]` |
| **Comercial** | Comece pelo diagnóstico e decida o investimento com a lista de riscos na mão |

### 11.4 Diferenciais a sustentar (regra da matriz diferencial × prova)

Diferencial sem prova **não entra** na frase final. Ver `04_dados_e_evidencias/matriz_diferencial_prova.md`.

| Diferencial | Nível | Status |
|---|---|---|
| Fluxo completo em um único contrato | `[P]` | Não exclusivo: Atex, TechPlus e Tesla também descrevem projeto, execução e laudo (Etapa 3). Precisa de prova |
| Responsável técnico único com credencial | `[E06]` | `[CONFIRMAR]`: Lattes, CREA, ART anonimizada |
| Experiência com máquina importada | `[E10]` | `[CONFIRMAR]`: pelo menos 1 caso documentado |
| Engenharia integrada (CAD/CAE, estruturas, robótica) | `[CONFIRMAR]` | Capacidade por área |
| Clientes do site (Cargill, CCR, DGS, Hydac, Graneisa) | Autorização do grupo | Não confirmados como clientes **de NR-12**; não usar como case de NR-12. Bombril e CGR a confirmar |

---

## 12. Segmento "máquinas importadas": gancho de campanha, não recorte exclusivo

**Decisão 13 (30/11/2026):** a oferta principal é segurança de máquinas e adequação à NR-12. Máquina importada é um **segmento e uma situação de entrada comercial**, usada para testar uma hipótese de demanda.

- **Origem:** relato do professor, sem dado que o sustente como mercado `[E12][H]`.
- **Plausibilidade normativa:** a norma proíbe importar e comercializar máquina que não a atenda (12.15.2) `[F10]`. Normas chinesas existem, mas não garantem o atendimento ao texto brasileiro `[F20]`.
- **Experiência relatada:** já adequou máquina importada, com esquema em mandarim e sem código-fonte do CLP `[E10]`. Falta documentar.
- **Apoio de contexto:** a China respondeu por 32% das máquinas importadas em 2025 e por 36% de jan a ago/2026; importados somam quase metade do consumo (fonte setorial ABIMAQ) `[F21]`. **Isso mostra aumento da importação, não falta de adequação.**
- **Campanha ativa:** "Check-up NR-12 de máquina importada" é o degrau 1 com foco em importadas (frase B, Etapa 4).
- **Como comprovar:** casos documentados da Titans, conversas com profissionais de SST e manutenção, pesquisa anônima, Comex Stat (NCM 84 e 85), volume de busca (Etapas 2 e 5). Entrevistar compradores de importadas é inviável como planejado `[E13]`.
- **Cuidado de método:** importação alta **não prova** falta de adequação.

---

## 13. Impacto financeiro: categorias, não cálculo

A v2 citava "custo de multa, afastamento e acidente" como problema resolvido. Isso vale como **categoria de risco**, não como número.

| Item | Situação |
|---|---|
| Valor vigente das multas | **Não incorporado.** Falta a tabela vigente (Anexo I da NR-28) `[L]` |
| Custo de acidente | **Sem estimativa própria** `[L]` |
| Custo de adequar | R$ 8 mil a R$ 20 mil por máquina é **ordem de grandeza relatada** `[E09]`, não tabela da Titans e **não publicável** |
| Hipótese H4 (adequar custa menos que não adequar) | **Não comprovada** |

Até haver cálculo documentado, usar "potencial impacto financeiro" e não "custo de multa" como argumento quantitativo.

---

## 14. Regra principal do PDF aplicada à Etapa 1

| Pergunta | Resposta |
|---|---|
| **Por quê** | A NR-12 vale para máquinas novas e usadas, e a dúvida sobre conformidade expõe pessoas e empresa `[F10]` |
| **Para quem** | Gerentes e engenheiros industriais de SP e região, até ~200 km `[E01]` |
| **Com qual conteúdo** | Fluxo, entregas por fase e enquadramento da máquina |
| **Com qual objetivo** | Gerar pedidos de diagnóstico e RFQs |
| **Investimento** | Definir nas Etapas 6 e 11 (a mídia é simulação, decisão 12) |
| **Levando o cliente para onde** | Página `/adequacao-nr-12` e landing `/adequacao-nr-12/diagnostico` |
| **Resultado esperado** | O cliente entende o serviço como projeto de engenharia com entregas definidas |

**Validação do entregável:** *"Isto poderia realmente ser utilizado pela Titans?"* **Ainda não.** As seções 10 e 11 só podem ser usadas depois de resolvidos os itens `[CONFIRMAR]` e `[REVISÃO TÉCNICA]` da seção 15.

---

## 15. Situação das pendências

### 15.1 Resolvido e incorporado

- [x] Recorte: importadas como gancho de campanha (decisão 13) → seções 0, 6 e 12
- [x] Correção da linha "Penalidades" (Portaria 1.758/2026) → seção 2
- [x] Itens 12.1.2, 12.1.9.2, 12.1.11, 12.15.2, 12.1.3 e 12.1.4 lidos no texto (relatório de validação, 12/11/2026) → seção 2
- [x] ME/MEI corrigido (sem isenção geral) → seção 2
- [x] Frase "a China não tem norma" substituída → seção 2
- [x] Separação entre requisito, capacidade relatada, proposta e hipótese → seção 0
- [x] Separação entre entregáveis, benefícios e o que não se promete → seção 7
- [x] Aplicações reduzidas a três sustentadas por relato → seção 6
- [x] Status do documento: **Parcial**

### 15.2 Pendente de confirmação da Titans

- [ ] Escopo real de cada fase e o que é interno ou subcontratado
- [ ] Responsável técnico: Lattes, consulta ao CREA, exemplo de ART anonimizada `[E18]`
- [ ] Se a ART, o laudo, o manual e a validação ISO 13849-2 fazem parte do escopo
- [ ] Método de análise de risco (HRN ou outro)
- [ ] Cases de NR-12 autorizáveis, com autorização escrita; confirmar Bombril e CGR
- [ ] Equipe: "mais de 20 pessoas" (LinkedIn) ou "núcleo fixo e rede" (site)
- [ ] Preço, escopo e prazo do diagnóstico (decisão 14, em aberto)
- [ ] Capacidade: projetos por mês absorvíveis por um único responsável técnico
- [ ] **Revisão técnica** do Leandro ou engenheiro da Titans (lista de normas, PLr/PL, relé, "atinge a categoria")

### 15.3 Hipótese para as etapas seguintes

- [ ] H1: demanda por adequação em máquinas importadas (Etapa 2: Comex Stat, busca, conversas)
- [ ] H4: custo de adequar × custo de não adequar (falta tabela vigente de multas e custo de acidente)
- [ ] Prioridade de setores e máquinas (Etapa 2, seção 3, notas C1 a C5)
- [ ] Âmbito temporal da NBR 16746 e requisitos de idioma `[VERIFICAR NORMA]`
- [ ] Trocar fontes secundárias por fonte primária (DOU/gov.br) para o artigo

---

## 16. Fontes

Códigos em `00_gestao/fontes_e_validacao.md`. **Atenção:** os códigos F10 e F16 a F21 são citados neste e em outros arquivos, e passaram a ter linha na tabela de fontes em 08/12/2026, com link a preencher (ver `registro_de_alteracoes_etapa_1_v3.md`).

- **F1** Portaria MTE nº 224/2024 · **F2** Portaria MTE nº 344/2024 · **F3** Portaria SEPRT nº 916/2019 · **F4** CBIC/CNI, texto da NR-12 de 2019
- **F5** Observatório SST/SmartLab (acidentes 2012–2022) · **F7** ABIMAQ, materiais sobre NR-12 · **F8** Portaria MTE nº 104/2026 (NR-28)
- **F10** Texto consolidado da NR-12 (gov.br) · **F19** Portaria MTE nº 1.758/2026 · **F20** Normas chinesas de segurança de máquinas · **F21** ABIMAQ via imprensa, importações
- **S1** Site da Titans (leitura de 23/11/2026) · **E##** `04_dados_e_evidencias/entrevista_professor_leandro.md`
