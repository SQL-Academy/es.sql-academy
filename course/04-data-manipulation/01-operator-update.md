---
meta:
    title: "Actualizar datos: la sentencia UPDATE"
    description: "Cómo modificar datos de una tabla SQL con UPDATE: sintaxis de SET y WHERE, cambiar varias columnas en una sola consulta, actualizar según los datos de otra tabla y errores típicos. Ejemplos para MySQL y PostgreSQL."
---

# Actualizar datos: la sentencia UPDATE

Los datos que se añaden no siempre siguen siendo correctos: la gente se cambia de apellido, en los pagos aparecen erratas y hay que recalcular precios. Para corregir una fila sin borrarla se usa la sentencia `UPDATE`.

## Estructura general de una consulta con UPDATE

```sql
UPDATE nombre_tabla
SET campo_tabla = valor [, ...]
[WHERE condicion_seleccion];
```

- `nombre_tabla` — la tabla en la que se modifican los registros.
- `campo_tabla` — la columna a la que se asigna un valor nuevo. Puede haber varios pares `campo_tabla =
    valor` separados por comas.
- `valor` — el valor nuevo: un número, una cadena, una expresión como `price * 1.1` o `NULL`.
- `condicion_seleccion` (opcional) — qué filas modificar. Sin `WHERE` se modifican todas las filas de la tabla.

Por ejemplo, Andie (Andie Quincey) se ha cambiado el apellido: ahora es Andie Anthony.

Diagrama ER de la base de datos Family: [abrir en SQL Academy](https://sql-academy.org/es/guide/operator-update).

```sql
UPDATE FamilyMembers
SET member_name = 'Andie Anthony'
WHERE member_name = 'Andie Quincey';
```

| member_id | status   | member_name                     | birthday                 |
| --------- | -------- | ------------------------------- | ------------------------ |
| 1         | father   | Headley Quincey                 | 1960-05-13T00:00:00.000Z |
| 2         | mother   | Flavia Quincey                  | 1963-02-16T00:00:00.000Z |
| 3         | son      | ~~Andie Quincey~~ Andie Anthony | 1983-06-05T00:00:00.000Z |
| 4         | daughter | Lela Quincey                    | 1985-06-07T00:00:00.000Z |
| 5         | daughter | Annie Quincey                   | 1988-04-10T00:00:00.000Z |
| 6         | father   | Ernest Forrest                  | 1961-09-11T00:00:00.000Z |
| 7         | mother   | Constance Forrest               | 1968-09-06T00:00:00.000Z |
| 8         | daughter | Wednesday Addams                | 2005-01-13T00:00:00.000Z |

> Ten cuidado al actualizar datos. Si te olvidas de la cláusula `WHERE`, se actualizarán todos los registros de la tabla.

## Modificar varias columnas

Para modificar varias columnas a la vez, enumera después de `SET` los pares `campo_tabla = valor` separados por comas.
Por ejemplo, Andie compró 4 envases de leche a 25 cada uno, pero en el pago con identificador 3 se registraron por error 5 a 20. Corrijamos las dos columnas con una sola consulta:

```sql
UPDATE Payments
SET amount = 4, unit_price = 25
WHERE payment_id = 3;
```

| payment_id | date                     | family_member | good | amount  | unit_price |
| ---------- | ------------------------ | ------------- | ---- | ------- | ---------- |
| 1          | 2005-02-12T00:00:00.000Z | 1             | 1    | 1       | 2000       |
| 2          | 2005-03-23T00:00:00.000Z | 2             | 1    | 1       | 2100       |
| 3          | 2005-05-14T00:00:00.000Z | 3             | 4    | ~~5~~ 4 | ~~20~~ 25  |
| 4          | 2005-07-22T00:00:00.000Z | 4             | 5    | 1       | 350        |
| 5          | 2005-07-26T00:00:00.000Z | 4             | 7    | 2       | 150        |
| 6          | 2005-02-20T00:00:00.000Z | 5             | 6    | 1       | 100        |
| 7          | 2005-07-30T00:00:00.000Z | 2             | 6    | 1       | 120        |
| 8          | 2005-09-12T00:00:00.000Z | 2             | 16   | 1       | 5500       |
| 9          | 2005-09-30T00:00:00.000Z | 5             | 15   | 1       | 230        |
| 10         | 2005-10-27T00:00:00.000Z | 5             | 15   | 1       | 230        |
| 11         | 2005-11-28T00:00:00.000Z | 5             | 15   | 1       | 250        |
| 12         | 2005-12-22T00:00:00.000Z | 5             | 15   | 1       | 250        |
| 13         | 2005-08-11T00:00:00.000Z | 3             | 13   | 1       | 2200       |
| 14         | 2005-10-23T00:00:00.000Z | 2             | 14   | 1       | 66000      |
| 15         | 2005-02-03T00:00:00.000Z | 1             | 9    | 5       | 8          |
| 16         | 2005-03-11T00:00:00.000Z | 1             | 9    | 5       | 7          |
| 17         | 2005-03-18T00:00:00.000Z | 2             | 9    | 3       | 8          |
| 18         | 2005-04-20T00:00:00.000Z | 1             | 9    | 8       | 8          |
| 19         | 2005-05-13T00:00:00.000Z | 1             | 9    | 5       | 7          |
| 20         | 2005-06-11T00:00:00.000Z | 2             | 9    | 3       | 150        |
| 21         | 2006-01-12T00:00:00.000Z | 3             | 10   | 1       | 100        |
| 22         | 2006-03-12T00:00:00.000Z | 1             | 5    | 3       | 10         |
| 23         | 2005-06-05T00:00:00.000Z | 1             | 8    | 1       | 300        |
| 24         | 2005-06-20T00:00:00.000Z | 3             | 6    | 8       | 150        |
| 25         | 2005-06-21T00:00:00.000Z | 2             | 9    | 3       | 150        |
| 26         | 2005-06-22T00:00:00.000Z | 5             | 18   | 1       | 16         |
| 27         | 2005-06-22T00:00:00.000Z | 3             | 17   | 1       | 59         |
| 28         | 2006-01-15T00:00:00.000Z | 1             | 11   | 1       | 10000      |

Todas las columnas enumeradas cambian en las mismas filas: las que cumplen la condición de `WHERE`.

## Valores calculados

El valor nuevo se puede calcular a partir del anterior; por ejemplo, para duplicar todos los precios:

```sql
UPDATE Payments
SET unit_price = unit_price * 2;
```

En la expresión también puedes usar otras columnas de la misma fila, siempre que sus tipos sean compatibles.
Por ejemplo, vamos a registrar el pago con identificador 3 como una sola unidad: en `unit_price` quedará el importe de toda la compra y en `amount`, el valor 1.

```sql
UPDATE Payments
SET unit_price = unit_price * amount,
    amount = 1
WHERE payment_id = 3;
```

**Orden de las asignaciones en SET**

**MySQL**

En un `UPDATE` sobre una sola tabla, las asignaciones de `SET` se ejecutan de izquierda a derecha, y la siguiente expresión ya ve el valor nuevo de la columna.
Si cambias el orden de las asignaciones, `unit_price` se multiplicará por el 1 que ya se ha escrito en `amount` y no cambiará:

```sql
UPDATE Payments
SET amount = 1,
    unit_price = unit_price * amount
WHERE payment_id = 3;
```

Por eso, la columna que interviene en el cálculo de otras debes modificarla la última.

**PostgreSQL**

Todas las expresiones de `SET` se calculan con los valores que tenía la fila antes del cambio, así que el orden de las asignaciones da igual.
Esta consulta dará el mismo resultado:

```sql
UPDATE Payments
SET amount = 1,
    unit_price = unit_price * amount
WHERE payment_id = 3;
```

## Actualizar según los datos de otra tabla

A veces las filas que hay que actualizar se eligen según los datos de otra tabla. Por ejemplo, resulta que en todos los pagos de caviar el precio registrado es la mitad del real.
La forma más sencilla es usar una subconsulta en `WHERE`:

```sql
UPDATE Payments
SET unit_price = unit_price * 2
WHERE good IN (
    SELECT good_id
    FROM Goods
    WHERE good_name LIKE '%caviar%'
);
```

**MySQL**

Lo mismo se puede conseguir combinando las tablas con `JOIN` directamente en la consulta `UPDATE`:

```sql
UPDATE nombre_tabla_1
JOIN nombre_tabla_2 ON condicion_combinacion
SET nombre_tabla_1.campo_tabla = valor [, ...]
[WHERE condicion_seleccion];
```

- `nombre_tabla_1` — la tabla en la que se modifican los registros.
- `nombre_tabla_2` — la tabla que se combina y según cuyos datos se seleccionan las filas y se calculan los
  valores nuevos.
- `condicion_combinacion` — cómo se relacionan las filas de las dos tablas, por ejemplo `nombre_tabla_1.campo =
    nombre_tabla_2.campo`.
- `condicion_seleccion` (opcional) — qué filas modificar. En la condición se pueden comprobar columnas de ambas tablas.

```sql
UPDATE Payments
JOIN Goods ON Payments.good = Goods.good_id
SET Payments.unit_price = Payments.unit_price * 2
WHERE Goods.good_name LIKE '%caviar%';
```

**PostgreSQL**

Lo mismo se puede conseguir enumerando las tablas adicionales después de `FROM`:

```sql
UPDATE nombre_tabla_1
SET campo_tabla = valor [, ...]
FROM nombre_tabla_2
WHERE condicion_combinacion
[AND condicion_seleccion];
```

- `nombre_tabla_1` — la tabla en la que se modifican los registros. No hace falta repetirla después de
  `FROM`.
- `campo_tabla` — una columna de la tabla `nombre_tabla_1`. Delante de ella no se indica el nombre de la
  tabla.
- `nombre_tabla_2` — una tabla adicional según cuyos datos se seleccionan las filas y se calculan los
  valores nuevos.
- `condicion_combinacion` — cómo se relacionan las filas de las dos tablas, por ejemplo `nombre_tabla_1.campo =
    nombre_tabla_2.campo`.
- `condicion_seleccion` (opcional) — una condición adicional: cuáles de las filas relacionadas modificar.

```sql
UPDATE Payments
SET unit_price = unit_price * 2
FROM Goods
WHERE Payments.good = Goods.good_id
    AND Goods.good_name LIKE '%caviar%';
```

**MySQL**

**Subconsulta sobre la tabla que se modifica**

En una subconsulta no se puede leer la misma tabla que está modificando `UPDATE`.
Por ejemplo, así no podrás duplicar el precio de los pagos que están por debajo de la media:

```sql
UPDATE Payments
SET unit_price = unit_price * 2
WHERE unit_price < (SELECT AVG(unit_price) FROM Payments);
```

La consulta terminará con un error:

```sql
ERROR 1093 (HY000): You can't specify target table 'Payments' for update in FROM clause
```

Puedes sortear esta limitación envolviendo la subconsulta en otro `SELECT`. Así, primero se calcula el precio medio y se guarda en una tabla temporal, y la actualización lee ya de ella:

```sql
UPDATE Payments
SET unit_price = unit_price * 2
WHERE unit_price < (
    SELECT avg_price
    FROM (SELECT AVG(unit_price) AS avg_price FROM Payments) AS stats
);
```

## Errores típicos

### Olvidar el WHERE

Una consulta sin condición modificará todas las filas de la tabla. Comprueba primero la condición con una consulta `SELECT` y solo después ponla en el `UPDATE`.

### AND en lugar de coma en SET

La consulta de abajo no modifica dos columnas: todo lo que queda a la derecha del primer `=` se considera una única expresión lógica.

```sql
UPDATE Payments
SET amount = 4 AND unit_price = 25
WHERE payment_id = 3;
```

**MySQL**

La consulta se ejecutará sin errores y guardará en `amount` el resultado de esa expresión (`0` o `1`), mientras que `unit_price` no cambiará.

**PostgreSQL**

La consulta terminará con un error:

```sql
ERROR: argument of AND must be type boolean, not type integer
```

Para modificar las dos columnas, las asignaciones se separan con una coma. Así `SET` sabe dónde termina una y empieza la siguiente:

```sql
UPDATE Payments
SET amount = 4, unit_price = 25
WHERE payment_id = 3;
```

### Comparar con NULL usando =

La condición `WHERE campo = NULL` no se cumple para ninguna fila, así que la consulta no modificará nada. Para comprobar si un valor está vacío, usa `IS NULL`.

## Ponte a prueba

Algunos usuarios de la tabla `Users` no tienen indicada la fecha de confirmación del correo: la columna `email_verified_at` es `NULL`. ¿Cuántas filas modificará esta consulta?

```sql
UPDATE Users
SET email_verified_at = '2024-01-01'
WHERE email_verified_at = NULL;
```

1. Todas las filas en las que email_verified_at es NULL — Comparar con NULL usando = nunca da verdadero, así que la condición no se cumple ni siquiera para esas filas. Para encontrarlas hay que escribir IS NULL.

2. Todas las filas de la tabla — La consulta sí tiene condición WHERE, solo que no se cumple para ninguna fila. Solo una consulta sin WHERE modificaría todas las filas.

3. **Respuesta correcta:** Ninguna — La condición email_verified_at = NULL no se cumple para ninguna fila, ni siquiera para las que de verdad tienen el valor vacío. Para esa comprobación necesitas IS NULL.
