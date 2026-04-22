# SIPOC

| Fornecedores | Entradas | Processo (alto nivel) | Saidas | Clientes |
| --- | --- | --- | --- | --- |
| Planejamento | Lista de pedidos | 1. Liberar pedidos | Pedidos liberados | Picking |
| WMS | Enderecos e estoque | 2. Roteirizar separacao | Roteiro de picking | Picking |
| Estoque | Produtos disponiveis | 3. Separar itens | Itens separados | Conferencia |
| Picking | Operadores | 4. Conferir e embalar | Pedido conferido | Expedicao |
| Suprimentos | Caixas e etiquetas | 5. Entregar na doca | Pedido pronto | Transporte |
