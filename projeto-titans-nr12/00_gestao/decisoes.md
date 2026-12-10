# Registro de decisões
Formato: **Decisão** | **Alternativas consideradas** | **Justificativa** | **Data**

1. **REVISADA em 08/12/2026 (ver decisão 13).** Tema do grupo = NR-12 (Grupo 4 do PDF). A redação original dizia "com recorte em máquinas importadas"; o recorte exclusivo foi substituído por **oferta geral de segurança de máquinas e adequação à NR-12, com máquinas importadas como campanha (gancho)**. Justificativa: _escreva com suas palavras_.

2. **Escopo = somente NR-12.** Retrofit e automação (ideia do professor para uma segunda fase) ficam estacionados. Alternativa: manter como cross-sell. Justificativa: foco e profundidade. Data: 26/10/2026. Reavaliar ao final do ciclo 3.

3. **Duas páginas no site: institucional (`/adequacao-nr-12`, indexável) e landing do diagnóstico (`/adequacao-nr-12/diagnostico`, noindex).** Alternativa: uma página só. Justificativa: separar SEO de conversão e evitar canibalização [H]. Data: 16/11/2026.

4. **Protótipo do site por ferramenta de criação (Lovable e similares), via prompt versionado em `05_prompts_ferramentas`.** Alternativa: construir o site do zero. Justificativa: velocidade e entrega de protótipo visual exigida na Etapa 6. O resultado não vira entrega final sem revisão da Titans. Data: 16/11/2026.

5. **Paleta provisória: preto, branco e vermelho (#E10600).** O vermelho exato da marca será confirmado com a Titans; cores ficam em variáveis. Data: 16/11/2026.

6. **Stack do protótipo: TanStack Start (React/TypeScript) com SSR, gerado pela Lovable.** Alternativa: HTML estático. Justificativa: a Lovable entrega com SSR, o que atende à exigência de conteúdo no HTML (Etapa 3, alerta de indexação). O código é protótipo e só vira entrega final após os ajustes e a revisão da Titans. Data: 16/11/2026.

7. **RESOLVIDA em 18/11/2026 (ver item 8). Era: bloquear ou aceitar e-mails gratuitos no formulário.** A Lovable bloqueou (gmail, hotmail etc.), o que o prompt não pedia. Alternativas: manter o bloqueio (filtra lead, mas pode perder dono de PME, Persona 2) ou aceitar e marcar o lead como "e-mail não corporativo". O prompt v2 propõe a segunda. Decidir com a Titans. Data: 16/11/2026.

8. **Formulário aceita e-mail gratuito e marca o lead como "não corporativo" (`email_corporativo=false`).** Alternativa: manter o bloqueio. Justificativa: não perder o dono de PME (Persona 2) e ainda permitir a qualificação do lead. Data: 18/11/2026.

9. **Leads são gravados em banco do projeto (tabela `leads`), além do webhook opcional.** Alternativa: só webhook. Justificativa: evitar perda de lead enquanto o webhook não existe. Consequência: a política de privacidade precisa descrever o armazenamento (LGPD). Data: 18/11/2026.

10. **Banner de consentimento para GA4 e Meta Pixel: implementado em 23/11/2026** (scripts só após "Aceitar"). Falta a Titans confirmar a decisão e revisar o texto do banner e da política de privacidade. Data: 18/11/2026 (proposta), 23/11/2026 (implementação).

11. **`/robots.txt` gerado dinamicamente a partir de `SITE_URL`** (arquivo estático removido). Alternativa: editar o arquivo à mão. Justificativa: evitar esquecer a linha do sitemap quando o domínio sair. Data: 23/11/2026.

12. **Os R$ 1.000 de mídia (Etapa 11) são uma simulação acadêmica: não haverá gasto real.** Alternativa: gastar de verdade em Google e Meta. Justificativa: estágio do projeto e do campeonato. Consequências: (a) os números de desempenho são **[S]** (simulados) ou previsões das próprias ferramentas, **nunca [C]**; (b) a rotina de otimização (`07_midia_paga/03_rotina_otimizacao/`) é escrita para valer igual se a Titans liberar verba real; (c) H2 e H3 ficam como desenho de teste, sem resultado. Data: 30/11/2026.

13. **"Máquinas importadas" é campanha dentro da oferta geral (hook), não o recorte único. FECHADA.** É a proposta 11 do `registro_de_alteracoes_etapas_2_a_5_v3.md`, agora aceita. Alternativa: recorte exclusivo. Justificativa: H1 tem apoio qualitativo [E] e de contexto [F21], mas falta evidência de que máquinas importadas chegam sem adequação. Consequências: frase B (Etapa 4) fica ativa na campanha; **revisar a decisão 1 e a pergunta central em `hipoteses_de_pesquisa.md`**, que ainda falam em "recorte em máquinas importadas". Data: 30/11/2026.

14. **EM ABERTO: preço, escopo e prazo do Diagnóstico NR-12.** O Prof. Leandro ainda não respondeu. Alternativas: gratuito, ~R$ 200 [E08], valor intermediário (modelo híbrido proposto na Etapa 4, seção 3). Regra provisória: **nenhum anúncio, post ou slide cita preço ou "gratuito"**; a landing e o deck mantêm `[PREENCHER]`; a simulação S03 compara os três cenários. Decidir antes de qualquer uso real. Data: 30/11/2026.

15. **Etapa 1 reclassificada como Parcial e reescrita em v3 (revisão de precisão).** O fluxo de seis fases passa a ser tratado como **proposta de serviço [P]** até a Titans confirmar o que executa; "laudo com ART", "um único responsável técnico" e "manual em português" passam a ter redação condicional; entregáveis, benefícios e o que não se promete ficam separados; aplicações prioritárias reduzidas a três sustentadas por relato. Alternativa: manter a v2. Justificativa: a v2 afirmava como capacidade da Titans o que ainda era proposta do grupo. Consequência: os entregáveis 01 e 02 só ficam "Prontos" após confirmação da Titans e revisão técnica do Leandro. Data: 08/12/2026.
