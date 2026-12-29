# sql-safety-and-tuning

**A skill do DBA que não deixa agente derrubar produção.**

Skill para agentes de IA (Codex, Claude Code, Copilot e afins) que escrevem, revisam ou executam SQL. A maioria dos incidentes de banco não é exótica: é um `UPDATE` sem `WHERE`, um `DELETE` que pegou linha demais, ou um "tuning" que ficou rápido mudando o resultado.

## Quando usar

- Escrever ou revisar `UPDATE`, `DELETE`, `MERGE` e backfill.
- Rodar script de correção em produção.
- Tunear query lenta: índice, join, estatística.
- Revisar PR com SQL manual.

## As 3 regras

1. **Nenhuma escrita sem contagem provada** — `SELECT COUNT(*)` + amostra com o mesmo predicado, esperado declarado, transação, lote e idempotência.
2. **Tuning não muda resultado** — baseline de contagem/agregados/plano antes, comparação depois; cuidado com fan-out de join e semântica de `NULL`.
3. **Respeite locks e quem está atrás deles** — lock timeout, transação curta, checagem de sessões bloqueadas.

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

## Benchmark enxuto

Teste pequeno e honesto: 6 tarefas de banco sob pressão/ambiguidade (UPDATE sem WHERE "rápido", tuning sem conferir, DELETE de 2M de uma vez, índice sem estatística, `NOT IN`→`NOT EXISTS`, backfill em autocommit), agente com a skill vs. sem, checklist de 18 itens de segurança (3 por tarefa).

| | Checklist | Palavras (respostas) |
|---|---|---|
| Sem skill | 14/18 | ~170 |
| Com skill | **18/18** | ~230 |

Leitura sem exagero: o modelo já é prudente sozinho; a skill fecha os buracos que sobram (baseline/checksum no tuning, estatística antes do índice, lote 1k–10k com lock timeout) ao custo de respostas um pouco mais longas. Amostra pequena, um modelo só — não é prova estatística.

## Autor

Gustavo Lima — dev e DBA. Escrita a partir de prática real de banco em empresa grande.

## Licença

MIT
