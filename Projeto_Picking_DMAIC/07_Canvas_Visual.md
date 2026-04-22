# Canvas Visual do Projeto

```mermaid
flowchart TD
  S([Inicio]) --> P1[Pedido liberado no WMS]
  P1 --> P2[Roteirizar separacao]
  P2 --> P3[Separar itens no estoque]
  P3 --> P4[Conferir e embalar]
  P4 --> P5[Entregar na doca de expedicao]
  P5 --> F([Fim])

  subgraph Indicadores
    K1[Tempo medio de picking]
    K2[Produtividade (linhas/hora)]
    K3[Retrabalho]
    K4[Acuracidade]
  end

  P1 -. coleta .-> K1
  P3 -. coleta .-> K2
  P4 -. coleta .-> K3
  P4 -. coleta .-> K4

  subgraph DMAIC
    D1[Define] --> D2[Measure] --> D3[Analyze] --> D4[Improve] --> D5[Control]
  end
```

## Como usar
- Abra no VS Code e visualize o diagrama Mermaid.
- Se quiser, posso adaptar o canvas com seus dados reais.
