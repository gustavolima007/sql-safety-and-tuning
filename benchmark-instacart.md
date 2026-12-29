# Benchmark Instacart — sql-safety-and-tuning

Dataset: The Instacart Online Grocery Shopping Dataset 2017 (Kaggle `instacart-market-basket-analysis`), importado em SQLite local por script. **3.421.083 pedidos** (`orders`) e **32.434.489 itens** (`order_products__prior`). Melhor de 5 execuções por consulta, com 1 aquecimento antes. Resultado conferido por checksum das linhas antes/depois — idêntico em todas.

## Antes → depois (skill aplicada)

| Consulta de tela | Sem skill (sem índices) | Com skill | Melhora | Mesmo resultado |
|---|---|---|---|---|
| Q1 Pedidos de um usuário, ordenado | 140,95 ms | 0,043 ms | **99,97%** | sim |
| Q2 Produtos de um pedido, ordenado | 5.247,33 ms | 0,018 ms | **~100%** | sim |
| Q3 Reordenados de um usuário (join + filtro + grupo) | 14.751,58 ms | 0,054 ms | **~100%** | sim |
| Q4 Pedidos domingo 8h (filtro pouco seletivo) | 210,44 ms | 1,237 ms | **99,41%** | sim |
| **Total das 4** | **20.350,3 ms** | **1,35 ms** | **99,99%** | sim |

## O que a skill fez

1. Gravou baseline: tempo, plano (`SCAN` nas tabelas) e checksum de cada consulta.
2. Sugeriu índices nas colunas de filtro/join/ordenação e **mediu um por um**:
   - `orders(user_id, order_number)` — mantido (Q1: 140,95 → 0,029 ms na medição do candidato).
   - `order_products(order_id, add_to_cart_order)` — mantido (Q2: 5.247 → 0,020 ms).
   - `order_products(reordered, product_id)` — **descartado**: baixa seletividade fez o otimizador escolher um plano péssimo e Q3 saltou de 14,8 s para **90,1 s**. Sem medir, esse índice "óbvio" teria entrado e piorado a tela em ~6x.
   - `orders(order_dow, order_hour_of_day)` — mantido (Q4: 210,44 → 1,17 ms).
3. Rodou `ANALYZE` (estatísticas) e mediu de novo do mesmo jeito.
4. Conferiu resultado idêntico por checksum em todas as consultas.

## Leitura honesta

- Em tabela grande (32 milhões de itens) com filtro seletivo de tela, índice certo muda a ordem de grandeza: segundos → fração de milissegundo. É o cenário oposto do Olist (100 mil pedidos, já performático, ganho total ~9%).
- O valor da skill não é só criar índice: é **medir antes/depois, descartar o índice que piora** (o de `reordered` piorava 6x) e provar que o resultado não mudou.
- SQLite local, não Oracle de produção: prova o método e a ordem de grandeza, não promete número de empresa. Consulta de relatório que agrega quase tudo continua sem ganho de índice, como no Olist.
