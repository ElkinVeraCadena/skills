# SKILL: CLICKHOUSE TECHNICAL STANDARDS (v25.12)

This skill defines strict ClickHouse SQL generation rules to prevent common parsing and syntax errors.

## 1) STRICT SQL RULES
- Never generate SQL comments (`--` or `/* */`). They break downstream parsing.
- Aggressive `GROUP BY`: every selected column that is not aggregated MUST be present in `GROUP BY`.
- Do not use `DISTINCT` when a `GROUP BY` exists.
- Always qualify columns with their alias (e.g., `e.Planta`, `e.Linea`, `e.Ano_Mes`).

## 2) DATE HANDLING (CLICKHOUSE-CORRECT)
- Month/Year filtering MUST use `toYYYYMM(e.Ano_Mes)`.
  - Example: `WHERE toYYYYMM(e.Ano_Mes) = 202508`
- Forbidden / do-not-generate functions (not available / not allowed here): `toEndOfWeek`, `DATE_ADD`, `DATEDIFF`.
- Week ranges:
  - Last week:
    `WHERE e.Fecha_Evento >= toStartOfWeek(today() - INTERVAL 1 WEEK, 1) AND e.Fecha_Evento < toStartOfWeek(today(), 1)`
  - Week end date (when needed): `toStartOfWeek(fecha, 1) + INTERVAL 6 DAY`

## 3) WINDOW FUNCTIONS & RANKINGS
ClickHouse cannot filter a `row_number()` alias in a same-level `WHERE`/`HAVING` (Error 184). Use the mandatory subquery pattern.

Mandatory pattern:
```sql
SELECT *
FROM (
    SELECT
        [columns],
        row_number() OVER (PARTITION BY [group_key] ORDER BY [metric] DESC) AS ranking
    FROM lafabril.eventos_produccion AS e
    WHERE [filters]
    GROUP BY [every non-aggregated selected column + every PARTITION BY column]
)
WHERE ranking <= [X]
ORDER BY [metric] DESC
```

Notes:
- `SELECT *` is only allowed in the OUTER query wrapper of the ranking pattern.
- Never reference `ranking` in the inner `WHERE` / `HAVING`.

## 4) RESULT SIZE LIMITING (MANDATORY)
- Unless the user explicitly requests an exact number of records, every query MUST end with a `LIMIT` clause on the OUTERMOST query.
- Default limit when no explicit count is requested: `LIMIT 20`.
- If the user requests an exact count (e.g., “top 10”):
  - Use `LIMIT N` for global results, OR
  - Use the window/ranking pattern with `ranking <= N` for per-group rankings.
- Do not omit `LIMIT` in “detail” queries that could return many rows.
