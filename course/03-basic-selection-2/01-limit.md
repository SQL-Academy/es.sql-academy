---
meta:
    title: "Limitar el resultado: la cláusula LIMIT"
    description: "Descripción y sintaxis de la cláusula SQL LIMIT para limitar el número de registros, ejemplos de uso y ejercicios de autoevaluación."
---

# Limitar el resultado: la cláusula LIMIT

La cláusula `LIMIT` permite obtener un rango concreto de registros de una o varias tablas.

## Estructura general de una consulta con LIMIT

**MySQL**

**Sintaxis con coma:**

```sql
SELECT campos_tabla
FROM nombre_tabla
LIMIT [filas_omitidas,] num_filas;
```

- `campos_tabla` — las columnas que aparecerán en el resultado.
- `nombre_tabla` — la tabla de la que se seleccionan los datos.
- `filas_omitidas` (opcional) — cuántas filas se omiten antes de mostrar el resultado. Si no lo indicas, se empieza
  por la primera fila.
- `num_filas` — cuántas filas se muestran. Si el resultado tiene menos filas, se muestran todas.

**Sintaxis con OFFSET:**

```sql
SELECT campos_tabla
FROM nombre_tabla
LIMIT num_filas [OFFSET filas_omitidas];
```

- `campos_tabla` — las columnas que aparecerán en el resultado.
- `nombre_tabla` — la tabla de la que se seleccionan los datos.
- `num_filas` — cuántas filas se muestran. Si el resultado tiene menos filas, se muestran todas.
- `filas_omitidas` (opcional) — cuántas filas se omiten antes de mostrar el resultado. Si no lo indicas, se empieza
  por la primera fila.

**PostgreSQL**

```sql
SELECT campos_tabla
FROM nombre_tabla
LIMIT num_filas [OFFSET filas_omitidas];
```

- `campos_tabla` — las columnas que aparecerán en el resultado.
- `nombre_tabla` — la tabla de la que se seleccionan los datos.
- `num_filas` — cuántas filas se muestran. Si el resultado tiene menos filas, se muestran todas.
- `filas_omitidas` (opcional) — cuántas filas se omiten antes de mostrar el resultado. Si no lo indicas, se empieza
  por la primera fila.

## Ejemplo de uso

Tomemos la tabla `Company`:

| id  | name       |
| --- | ---------- |
| 1   | Don_avia   |
| 2   | Aeroflot   |
| 3   | Dale_avia  |
| 4   | Air_France |
| 5   | British_AW |

Para mostrar las filas de la 3 a la 5, necesitas esta consulta:

**MySQL**

```sql
SELECT * FROM Company LIMIT 2, 3;
```

O, lo que es lo mismo:

```sql
SELECT * FROM Company LIMIT 3 OFFSET 2;
```

**PostgreSQL**

```sql
SELECT * FROM Company LIMIT 3 OFFSET 2;
```

La consulta devuelve este resultado:

| id  | name       |
| --- | ---------- |
| 3   | Dale_avia  |
| 4   | Air_France |
| 5   | British_AW |

En esta consulta se omiten las dos primeras filas de la tabla (1, 2) y después se muestran los tres registros siguientes (3, 4, 5).

Y ahora pruébalo tú mismo ⚡️

La demostración interactiva está disponible [en la lección de SQL Academy](https://sql-academy.org/es/guide/limit).
