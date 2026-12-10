# Briefing da landing — Diagnóstico NR-12

**Rota:** `/adequacao-nr-12/diagnostico` · **Indexação:** `noindex, follow` · **Status:** protótipo gerado/revisado; publicação operacional pendente.

## Objectivo e público

A página recebe a pessoa que clicou num anúncio ou CTA e deve reduzir a incerteza suficiente para iniciar um pedido. Fala com a pessoa técnica que precisa verificar a máquina e com a pessoa decisora que precisa priorizar o investimento.

## Estrutura aprovada

1. **Hero:** “Sua máquina está em conformidade com a NR-12?”; subtítulo sobre diagnóstico de engenharia; CTA.
2. **Problema:** risco conhecido, documentação incompleta, máquina importada sem elementos verificáveis.
3. **O que o diagnóstico entrega:** enquadramento, inventário/levantamento, identificação de perigos e lista priorizada de não conformidades. Não incluir entregas que a Titans não confirmar.
4. **Como continua:** diagnóstico → apreciação de risco/projeto → adequação → validação → documentação/laudo, conforme escopo contratado.
5. **Prova:** case anónimo apenas com autorização; ocultar o bloco se não houver prova.
6. **Formulário:** dados de contacto, cargo, localização, tipo de máquina, origem, quantidade, descrição e consentimento.
7. **FAQ:** máquina importada, parada de linha, documentação, atendimento regional e próximo passo — respostas técnicas aprovadas.
8. **CTA final:** diagnóstico e WhatsApp; RFQ como caminho alternativo para quem já quer cotar.

## Eventos e campos

`form_view`, `form_start`, `form_submit`, `click_whatsapp`, `click_rfq`, `scroll_75`. Guardar `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term` e a origem declarada pelo lead. O protótipo já prevê armazenamento no banco e consentimento; falta confirmar o banco real e o aviso de lead.

## Bloqueios

- `[PREENCHER]` preço, prazo, cidade/UF, telefone, e-mail/RFQ, domínio e política.
- `[CONFIRMAR]` webhook/e-mail de aviso, inserção anónima no banco, texto do case e resposta sobre parada de linha.
- Não publicar nem anunciar enquanto os bloqueios afectarem atendimento, privacidade ou conversão.
