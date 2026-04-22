# Plano de Medicao

## KPIs e definicoes

| KPI | Definicao | Formula | Fonte | Frequencia |
| --- | --- | --- | --- | --- |
| Tempo medio de picking | Tempo entre liberacao do pedido e entrega na doca | Soma tempos / pedidos | WMS + coleta em campo | Diario |
| Produtividade | Linhas separadas por hora por operador | Linhas / horas trabalhadas | WMS + apontamento | Diario |
| Retrabalho | Pedidos reprocessados | Pedidos retrabalhados / total | WMS | Semanal |
| Acuracidade | Pedidos sem erro de separacao | Pedidos corretos / total | Conferencia | Semanal |

## Metodo de coleta
- Extrair dados do WMS por periodo diario.
- Amostragem em campo para validar tempos e desvios.
- Padrao de registro unico para todos os turnos.

## Definicoes operacionais
- Tempo de picking inicia na liberacao do pedido no WMS.
- Tempo de picking termina na entrega na doca de expedicao.
- Produtividade considera apenas horas efetivas de separacao.

## Qualidade dos dados
- Validar 5% da amostra com observacao em campo.
- Tratar outliers acima de p95 com justificativa operacional.
- Garantir sincronizacao de horario entre WMS e apontamento.

## Linha de base
- Coletar 4 semanas antes da melhoria.
- Identificar variacao por turno, SKU e tipo de pedido.

## Metas
- Tempo medio: -20%.
- Produtividade: +15%.
- Retrabalho: -30%.
- Acuracidade: +10% relativo.

## Responsaveis
- Coleta: analista de processos.
- Validacao: supervisor e lider de picking.
- Reporte semanal: lider do projeto.
