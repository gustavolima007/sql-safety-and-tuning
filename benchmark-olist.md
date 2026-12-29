# Benchmark Olist — sql-safety-and-tuning

Dataset: Brazilian E-Commerce Public Dataset by Olist (Kaggle `olistbr/brazilian-ecommerce`), importado em SQLite local. 99.441 pedidos, 112.650 itens, 99.441 clientes, 32.951 produtos, 99.224 avaliações. Melhor de 7 execuções por consulta. Resultado conferido por contagem + checksum antes/depois.

## Antes → depois (skill aplicada)

| Consulta | Sem skill | Com skill | Melhora | Mesmo resultado |
|---|---|---|---|---|
| Q1 Tela: pedidos entregues SP, ordenado por data | 239,6 ms | 130,3 ms | **45,6%** | sim |
| Q2 Tela: itens de um vendedor, ordenado por preço | 351,4 ms | 356,0 ms | ~0% | sim |
| Q3 Tela: pedidos de um cliente | 14,0 ms | 0,01 ms | **99,9%** | sim |
| Q4 Relatório: receita por categoria | 636,6 ms | 645,6 ms | ~0% | sim |

## O que a skill fez

1. Gravou baseline: tempo, plano (`SCAN` + temp b-tree) e checksum.
2. Sugeriu índices nas colunas de filtro/join/ordenação: `orders(customer_id, order_purchase_timestamp)`, `customers(customer_state, customer_id)`, `orders(order_status, ...)`, `items(seller_id, price)`, `items(order_id)` + `ANALYZE`.
3. **Mediu um por um e descartou os que pioraram:** índice em `order_status` (baixa seletividade, quase tudo é "delivered") fez Q4 ir de 637 ms para 991 ms; `items(order_id)` fez Q2 piorar 37%. Índices mantidos: só os dois seletivos.
4. Conferiu resultado idêntico por checksum em todas.

## Leitura honesta

- Filtro seletivo (um cliente, um estado): ganho grande, 46–99,9%.
- Relatório que agrega quase a tabela inteira: índice não ajuda, e índice errado **piora** — o valor da skill aqui foi medir e não deixar o índice ruim entrar.
- SQLite local, não Oracle de produção: prova o método, não promete número de empresa.
