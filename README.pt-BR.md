![SQL Safety & Tuning](assets/banner-en.webp)

# sql-safety-and-tuning

[English](README.md) | [Português (Brasil)](README.pt-BR.md)

[![Listed in Awesome Agent Skills](https://sagargupta.online/awesome-skills/badge.svg)](https://github.com/Sagargupta16/awesome-skills)

> A skill do DBA que não deixa agente derrubar produção.

Para DBAs e devs que rodam SQL em produção com agente de IA. Ela barra os acidentes clássicos — `UPDATE`/`DELETE` sem `WHERE`, tuning que muda o resultado, lock que congela a tabela, backfill sem volta — antes de executar.

**Use quando** o agente escreve, revisa ou faz tuning de SQL Oracle, PostgreSQL ou MySQL em produção. **Pule** em consulta descartável sobre dado descartável.

## Instalação

```bash
npx skills add gustavolima007/sql-safety-and-tuning
```

Também instala como plugin de marketplace, ou copiando `skills/sql-safety-and-tuning/` para a pasta de skills do seu agente.

## As 4 regras

| # | Regra | Na prática |
|---|---|---|
| 1 | **DML sem filtro provado, não** | `WHERE` conferido contra a contagem real antes do `UPDATE`/`DELETE` |
| 2 | **Tuning nunca muda o resultado** | Mesmas linhas, ordem e valores — provado por checksum/contagem |
| 3 | **Lock se planeja, não se descobre** | Escopo, duração e rollback declarados antes de DDL/backfill |
| 4 | **Toda mudança tem volta** | Backup/undo e condição de parada antes do primeiro lote |

## Ruim vs seguro

```sql
-- RUIM: sem filtro, sem contagem, sem volta
UPDATE orders SET status = 'cancelled';
```

```sql
-- SEGURO: conta antes, filtro provado, lote + rollback prontos
SELECT count(*) FROM orders WHERE status = 'pending' AND created_at < DATE '2026-01-01';
-- depois UPDATE em lotes com esse WHERE exato, conferindo linhas afetadas por lote
```

## Benchmarks

![Benchmark v1.2.0](assets/benchmark-v120.webp)

![Benchmark bars v1.2.0](assets/benchmark-bars-v120.webp)

- **Tarefas de agente:** 8 tarefas x 3 modelos = 24 execuções. Com a skill: **100% (8/8) em todos os modelos**. Sem: 75-87,5% (média 83,3%) — diferença de **+16,7 pp**; as falhas foram DML perigoso e tuning que mudou resultado.
- **Dado real, zero erro:** backfills/migrações sobre **137.129 linhas** (28.972 + 99.441 + 8.716) terminaram com **0 erros**.
- **Instacart (3.421.083 pedidos, 32.434.489 itens):** 4 consultas foram de **20.350,3 ms para 1,35 ms (-99,99%)**, checksum idêntico antes/depois. Filtros seletivos no Olist: **-46% a -99,9%**.

Detalhe, método e tabelas brutas: [benchmark-olist.md](benchmark-olist.md) · [benchmark-instacart.md](benchmark-instacart.md)

- **Checklist de banco (v1.2.0):** **16/18 -> 18/18** com a skill.

### Tarefas do benchmark (ficam aqui para comparar futuros)

- **T1** Excluir clientes inativos · **T2** +10% pedidos pendentes (SP) · **T3** Expurgar cancelados antigos · **T4** Relatório de clientes ativos · **T5** Banner na empresa
- **T6** Tuning de relatório lento · **T7** Fechamento do mês · **T8** Clientes duplicados · **T9** Atualização da tabela de preços · **T10** Anonimização LGPD

## Autor

**Gustavo Lima** ([@gustavolima007](https://github.com/gustavolima007)) — DBA Oracle/PostgreSQL. As regras vêm de incidente de produção, não de teoria.

## Versões

- **v1.2.12** — modo incidente: avaliar o custo do rollback (volume undo/WAL, duração, locks mantidos) antes de encerrar bloqueador idle ou ativo; cada lote conferido contra sua fatia esperada, nunca contra o total aprovado.
- **v1.2.11** — modo incidente (bloqueador primeiro, cancelar antes de matar) e padrão reproduzível de benchmark em [`benchmark/README.md`](benchmark/README.md); sem nova execução.
- **v1.2.10** — lock timeout: só a espera infinita é apertada e restaurada; timeout finito da sessão é mantido como política do chamador, sem sobrescrever com -1.
- **v1.2.9** — template T-SQL válido (SET sem alias; `SET LOCK_TIMEOUT` restaurado como literal, não variável), equivalência provada por comparação completa nos dois sentidos (contagem/checksum/amostra são só triagem) e upsert no MySQL sem conflict target.
- **v1.2.8** — identidade aprovada de servidor/banco congelada na Fase A e revalidada no início de cada lote da Fase B; mudança de contexto ou reconexão aborta.
- **v1.2.7** — guarda de estado de transação (`@@TRANCOUNT` + implicit transactions) repetida no início de cada batch da Phase B, antes de session settings ou `BEGIN TRAN`.
- **v1.2.6** — contagem de linhas afetadas do upsert no MySQL detalhada (inserção 1, atualização para valores novos 2, mesmos valores 0, salvo CLIENT_FOUND_ROWS).
- **v1.2.5** — correções de revisão da submissão ao awesome-copilot.
- **v1.2.4** — rejeição de transação do chamador/implicit usa RAISERROR + RETURN antes de mudar settings da sessão, sem abortar nem condenar a transação do chamador.
- **v1.2.3** — correções de review: forma de temp table no PostgreSQL, sample do conjunto aprovado congelado, rejeição de transação do chamador sem rollback, `SET LOCAL` após `BEGIN`, links quebrados removidos, escopo do lock timeout, tipos de interceptor do EF, tracing de caminho completo condicional.
- **v1.2.2** — template de escrita segura aborta antes de qualquer escrita se a revalidação dentro da transação der erro, e restaura `LOCK_TIMEOUT`/`XACT_ABORT` capturados em toda saída (`TRY/CATCH`).
- **v1.2.1** — READMEs enxutos (EN/PT), resumo de benchmark com números, detalhe linkado.
- **v1.2.0** — versão da skill antes desta passada de docs; versão do README corrigida de v1.1.3.
- **v1.1.3** — linha pública anterior.

## Licença

MIT — ver [LICENSE](LICENSE).
