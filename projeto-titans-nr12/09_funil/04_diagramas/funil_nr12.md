# Diagrama do funil NR-12

```mermaid
flowchart TD
  A[Indicação / Google / LinkedIn / Meta / YouTube] --> B{Página ou WhatsApp}
  B --> C[Landing do diagnóstico]
  C --> D{Pedido completo?}
  D -- não --> E[Registar abandono e origem]
  D -- sim --> F[Triagem em até 1 dia útil]
  F --> G{Dentro da região e com máquina/problema?}
  G -- não --> H[Não qualificado / resposta transparente]
  G -- sim --> I[Conversa e visita]
  I --> J[Diagnóstico]
  J --> K[Proposta por degrau]
  K --> L[RFQ]
  L --> M[Contrato / execução / medição]
```

**Nota:** prazos após a triagem são `[PREENCHER]` pela Titans. O diagrama não deve ser apresentado como SLA fechado até aprovação.
