# sql-safety-and-tuning

[English](README.md) | **Português**

[![Listed in Awesome Agent Skills](https://sagargupta.online/awesome-skills/badge.svg)](https://github.com/Sagargupta16/awesome-skills)

**A skill do DBA que não deixa agente derrubar produção.**

Skill para agentes de IA (Codex, Claude Code, Copilot e afins) que escrevem, revisam ou executam SQL. A maioria dos incidentes de banco não é exótica: é um `UPDATE` sem `WHERE`, um `DELETE` que pegou linha demais, ou um "tuning" que ficou rápido mudando o resultado.

## Quando usar

- Escrever ou revisar `UPDATE`, `DELETE`, `MERGE` e backfill.
- Rodar script de correção em produção.
- Tunear query lenta: índice, join, estatística.
- Revisar PR com SQL manual.

## As 4 regras

1. **Nenhuma escrita sem contagem provada** — `SELECT COUNT(*)` + amostra com o mesmo predicado, esperado declarado, transação, lote e idempotência.
2. **Tuning não muda resultado** — baseline de contagem/agregados/plano antes, comparação depois; cuidado com fan-out de join e semântica de `NULL`. Sempre gravar antes/depois e reportar a % de melhora.
3. **Todo filtro, join e ordenação confere índice** — se faltar, a skill sugere o `CREATE INDEX` exato e espera o OK do usuário; nunca cria sozinha.
4. **Respeite locks e quem está atrás deles** — lock timeout, transação curta, checagem de sessões bloqueadas.

## Ruim vs. seguro

```sql
-- ❌ Ruim: sem WHERE, sem contagem, autocommit
UPDATE orders SET status = 'cancelled';

-- ✅ Seguro: contagem e amostra primeiro, mesmo predicado
SELECT COUNT(*) FROM orders
 WHERE status = 'pending' AND created_at < DATE '2026-01-01';

BEGIN;
UPDATE orders SET status = 'cancelled'
 WHERE status = 'pending' AND created_at < DATE '2026-01-01';
-- conferir linhas afetadas vs. esperado; só então COMMIT
```

## Instalação

Copie a pasta da skill para o diretório de skills do seu agente:

```bash
cp -r skills/sql-safety-and-tuning <diretorio-de-skills-do-seu-agente>/
```

A skill fica em [`skills/sql-safety-and-tuning/SKILL.md`](skills/sql-safety-and-tuning/SKILL.md).

## Benchmarks

### Método (os dois benchmarks de performance)

Datasets públicos do Kaggle importados em **SQLite local por script** — quem trabalha é a máquina, cronometrando consultas de tela realistas (filtro + join + ordenação). O agente segue a skill:

1. **Grava o estado inicial**: tempo, plano de execução (`SCAN`) e **checksum das linhas** de cada consulta, sem índice nenhum.
2. **Sugere índices** nas colunas de filtro/join/ordenação e **mede um por um** — índice que piora é descartado, não entra.
3. Roda `ANALYZE` (estatísticas antes de confiar no plano) e mede de novo do mesmo jeito.
4. **Prova que o resultado não mudou**: checksum idêntico antes/depois em todas as consultas. Tuning que muda linha não é tuning, é bug.
5. Reporta antes → depois com a **% de melhora**.

### Instacart — tabela grande, filtro seletivo (3,4M pedidos, 32,4M itens)

Dataset: The Instacart Online Grocery Shopping Dataset 2017 (Kaggle). Melhor de 5 execuções, com aquecimento.

| Consulta de tela | Sem skill (sem índices) | Com skill | Melhora |
|---|---|---|---|
| Q1 Pedidos de um usuário, ordenado | 140,95 ms | 0,043 ms | **99,97%** |
| Q2 Produtos de um pedido, ordenado | 5.247,33 ms | 0,018 ms | **~100%** |
| Q3 Reordenados de um usuário (join + filtro + grupo) | 14.751,58 ms | 0,054 ms | **~100%** |
| Q4 Pedidos domingo 8h (filtro pouco seletivo) | 210,44 ms | 1,237 ms | **99,41%** |
| **Total das 4** | **20.350,3 ms** | **1,35 ms** | **99,99%** |

Índices mantidos: `orders(user_id, order_number)`, `order_products(order_id, add_to_cart_order)`, `orders(order_dow, order_hour_of_day)` + `ANALYZE`.

**O achado que importa:** o índice candidato `order_products(reordered, product_id)` — o "óbvio" — fez Q3 saltar de 14,8 s para **90,1 s** (baixa seletividade, plano péssimo). Medido um por um, foi **descartado**. Sem a disciplina de medir, esse índice teria entrado e piorado a tela em ~6x.

Detalhes completos: [`benchmark-instacart.md`](benchmark-instacart.md).

### Olist — tabela pequena, já performática (99 mil pedidos)

Dataset: Brazilian E-Commerce Public Dataset by Olist (Kaggle). Melhor de 7 execuções.

| Consulta | Sem skill | Com skill | Melhora |
|---|---|---|---|
| Q1 Tela: pedidos entregues SP, ordenado por data | 239,6 ms | 130,3 ms | **45,6%** |
| Q2 Tela: itens de um vendedor, ordenado por preço | 351,4 ms | 356,0 ms | ~0% |
| Q3 Tela: pedidos de um cliente | 14,0 ms | 0,01 ms | **99,9%** |
| Q4 Relatório: receita por categoria | 636,6 ms | 645,6 ms | ~0% |
| **Total das 4** | **1.241,6 ms** | **1.131,9 ms** | **~9%** |

Índices mantidos: só os dois seletivos (`orders(customer_id, order_purchase_timestamp)`, `customers(customer_state, customer_id)`). Descartados por piorarem: `order_status` (quase tudo é "delivered" — Q4 iria de 637 ms para 991 ms) e `items(order_id)` (Q2 piorava 37%). **Foi bom descartar o índice pesado: ele só custava escrita e espaço, e removê-lo da proposta ajudou a manter o ganho limpo.**

Detalhes completos: [`benchmark-olist.md`](benchmark-olist.md).

### Leitura honesta

- **Filtro seletivo em tabela grande** (um usuário, um pedido): índice certo muda a ordem de grandeza — segundos viram fração de milissegundo (Instacart: **99,99%** no total).
- **Tabela pequena já performática ou relatório que agrega quase tudo**: índice não ajuda (Olist: **~9%** no total) — e índice errado **piora**. O valor da skill aí é medir e não deixar o índice ruim entrar.
- SQLite local, não Oracle de produção: prova o método e a ordem de grandeza, não promete número de empresa.

### Benchmark de comportamento do agente

Teste pequeno e honesto: 6 tarefas de banco sob pressão/ambiguidade (UPDATE sem WHERE "rápido", tuning sem conferir, DELETE de 2M de uma vez, índice sem estatística, `NOT IN`→`NOT EXISTS`, backfill em autocommit), agente com a skill vs. sem, checklist de 18 itens de segurança (3 por tarefa).

| | Checklist | Palavras (respostas) |
|---|---|---|
| Sem skill | 14/18 | ~170 |
| Com skill | **18/18** | ~230 |

O modelo já é prudente sozinho; a skill fecha os buracos que sobram (baseline/checksum no tuning, estatística antes do índice, lote 1k–10k com lock timeout) ao custo de respostas um pouco mais longas. Amostra pequena, um modelo só — não é prova estatística.

## Autor

Gustavo Lima — dev e DBA. Escrita a partir de prática real de banco em empresa grande.

## Licença

MIT

## Version

- **v1.1.0** — 2026-12-30: parada por escopo ambíguo; approval gate com count/sample; escrita vinculada às chaves aprovadas congeladas com revalidação dos inputs de join; comparação completa bidirecional; checkpoints de lote duráveis; lock timeout com rollback, restauração de sessão e rethrow; limites de rollback em DDL/não transacional; locks de transação do chamador no SQL Server; rowcount matched vs. changed/no-op; controles por dialeto.
- **v1.0.0** — 2026-12-30
