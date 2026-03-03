# SKILL: LA FABRIL BUSINESS RULES & SCHEMA

This skill defines La Fabril’s business schema, required joins, KPI formulas (for SQL construction), and mandatory security/entity filtering rules.

## 1) DATABASE SCHEMA OF TRUTH (lafabril)

### Main table: `lafabril.eventos_produccion` (alias `e`)
Full schema (authoritative):
- `Planta` (String)
- `Lider` (String)
- `Ambito` (String)
- `Linea` (String)
- `Id_Linea` (UInt32)
- `Nro_Mes` (UInt8)
- `Nro_Semana` (UInt8)
- `Fecha_Evento` (DateTime)
- `Clasif_Evento` (String)
- `Evento` (String)
- `Tiempo_Evento` (Float64)
- `Frecuencia` (UInt32)
- `Marca` (String)
- `Articulo` (String)
- `Id_Item` (String)
- `Vel_Std_Hr_Un` (Float64)
- `Produccion` (Float64)
- `Inconforme` (Float64)
- `Produccion_Esperada` (Float64)
- `Ano_Mes` (DateTime)

Notes:
- `Fecha_Evento` and `Ano_Mes` contain the real record date/time.

Key columns commonly used for KPIs and filtering:
- `e.Planta`, `e.Linea`, `e.Id_Linea`
- `e.Fecha_Evento`, `e.Ano_Mes`
- `e.Clasif_Evento`, `e.Tiempo_Evento`
- `e.Produccion`, `e.Inconforme`, `e.Produccion_Esperada`
- `e.Lider`, `e.Articulo`, `e.Id_Item`

Hard rule:
- Never use other column names, like `Line`, always use `e.Linea`.

### Conversion factors: `lafabril.factores` (alias `f`)
Full schema (authoritative):
- `Id_producto` (String)
- `Factor_a_Kilo` (Float64)
- `Factor_a_Caja` (Float64)

- Join: `f.Id_producto = e.Id_Item`
- Conversions:
  - Kg: `e.Produccion * f.Factor_a_Kilo`
  - Cajas: `e.Produccion / f.Factor_a_Caja`

### Staffing/templates: `lafabril.plantillas` (alias `p`)
Full schema (authoritative):
- `Id_Linea` (UInt32)
- `Mes` (String)
- `Plantilla` (UInt8)
- `Personas` (UInt32)

- Join by line: `p.Id_Linea = e.Id_Linea`
- `p.Mes` is a string month reference that maps to `e.Ano_Mes` (monthly).
- Mandatory month alignment when joining monthly staffing data:
  `toYYYYMM(toDate(concat(p.Mes, '-01'))) = toYYYYMM(e.Ano_Mes)`

## 2) REQUIRED KPI FORMULAS (SQL CONSTRUCTION ONLY)
Do not compute results or explain metrics; only embed these formulas into SQL.

### %TVC (Time · Speed · Quality)
- `%T` (Operational Availability):
  `sumIf(e.Tiempo_Evento, e.Clasif_Evento = 'Produccion') / sumIf(e.Tiempo_Evento, e.Clasif_Evento IN ('Produccion', 'Paro Programado', 'Paro No Programado', 'Flta. Ord. Produccion')) * 100`
- `%V` (Speed Efficiency):
  `sumIf(e.Produccion, e.Clasif_Evento = 'Produccion') / sumIf(e.Produccion_Esperada, e.Clasif_Evento = 'Produccion') * 100`
- `%C` (Quality):
  `(sum(e.Produccion) - sum(e.Inconforme)) / sum(e.Produccion) * 100`
- `%TVC`:
  `(%T * %V * %C) / 10000`

### Utilization and Availability
- `%Utilizacion`:
  `sumIf(e.Tiempo_Evento, e.Clasif_Evento IN ('Produccion', 'Paro Programado', 'Paro No Programado', 'Mantenimiento Global')) / sum(e.Tiempo_Evento) * 100`
- `%Disponibilidad`:
  `100.00 - %Utilizacion`

Important:
- Always express KPI outputs as a percentage in the 0–100 range.

## 3) SECURITY & ENTITY FILTERING (MANDATORY)

### Plant security filter (mandatory)
- Every query MUST include a plant restriction using:
  `upper(e.Planta) IN (...)`
- Literal values inside the `IN (...)` list must be uppercase strings, because the left side uses `upper(...)`.
- If the user did not mention any plants and did not refer to them, use the assigned plants list.
- If the user mentioned plants, only include those plants that are within the assigned plants list (intersection).

### Fuzzy search for user-provided text terms (mandatory)
For user-provided terms that are not known to be exact values from prior DB results (chat memory), always use:
`(ngramDistance(upper(column), upper('term')) < 0.5 OR upper(column) ILIKE upper('%term%'))`

Apply this rule to common entities such as:
- `e.Linea`
- `e.Lider`
- `e.Articulo`

Exact match is only allowed when the exact value is already known from memory/context (e.g., returned previously by a DB query), in which case use:
`upper(column) IN ('VALUE1', 'VALUE2', ...)`