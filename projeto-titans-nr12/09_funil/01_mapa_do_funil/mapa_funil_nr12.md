# Mapa do funil — NR-12

```mermaid
flowchart LR
 A[Conteúdo ou anúncio] --> B[Página NR-12 / landing]
 B --> C[Formulário ou WhatsApp]
 C --> D[Triagem]
 D --> E[Conversa / visita]
 E --> F[Diagnóstico]
 F --> G[Proposta por degrau]
 G --> H[RFQ / negociação]
 H --> I[Contrato e execução]
```

Cada passagem deve conservar origem/UTM, consentimento e estado. O mapa operacional completo, com dono, ferramenta, SLA e KPI, está em `02_etapas/etapa_14.md`.
