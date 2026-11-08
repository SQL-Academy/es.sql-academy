---
meta:
    title: "Combinación externa OUTER JOIN"
    description: "Cómo funcionan LEFT, RIGHT y FULL OUTER JOIN: filas sin coincidencia, NULL en el resultado y por qué salen más filas"
---

# Combinación externa OUTER JOIN

La combinación interna solo conserva las filas para las que se ha encontrado coincidencia en la segunda tabla. La combinación externa funciona de otra manera: devuelve siempre todas las filas de una de las tablas o de las dos, y la mitad que falta la rellena con valores `NULL`.

Hay tres tipos de combinación externa: izquierda (`LEFT`), derecha (`RIGHT`) y completa (`FULL`). Es obligatorio indicar el tipo: escribir solo `OUTER JOIN` no está permitido y da un error de sintaxis. En cambio, la palabra `OUTER` es opcional: `LEFT JOIN` y `LEFT OUTER JOIN` significan lo mismo, y a partir de aquí usaremos la forma corta.

> No lo confundas con un `JOIN` sin más: eso es una combinación interna, lo mismo que `INNER JOIN`.

## Combinación externa izquierda (LEFT OUTER JOIN)

Devuelve todas las filas de la tabla izquierda. Si una fila tiene coincidencia en la tabla derecha, las dos filas se unen; si no la tiene, las columnas de la tabla derecha se rellenan con `NULL`.

Como ejemplo, vamos a obtener de la base de datos el horario de timbres combinado con las clases correspondientes del horario de clases.

Diagrama ER de la base de datos Schedule: [abrir en SQL Academy](https://sql-academy.org/es/guide/outer-join).

Datos de la tabla `Timepair` (horario de timbres):

| id  | start_pair | end_pair |
| --- | ---------- | -------- |
| 1   | 08:30:00   | 09:15:00 |
| 2   | 09:20:00   | 10:05:00 |
| 3   | 10:15:00   | 11:00:00 |
| 4   | 11:05:00   | 11:50:00 |
| 5   | 12:50:00   | 13:35:00 |
| 6   | 13:40:00   | 14:25:00 |
| 7   | 14:35:00   | 15:20:00 |
| 8   | 15:25:00   | 16:10:00 |

Datos de la tabla `Schedule` (horario de clases):

| id  | date                     | class | number_pair | teacher | subject | classroom |
| --- | ------------------------ | ----- | ----------- | ------- | ------- | --------- |
| 1   | 2019-09-01T00:00:00.000Z | 9     | 1           | 11      | 1       | 47        |
| 2   | 2019-09-01T00:00:00.000Z | 9     | 2           | 8       | 2       | 13        |
| 3   | 2019-09-01T00:00:00.000Z | 9     | 3           | 4       | 3       | 13        |
| 4   | 2019-09-02T00:00:00.000Z | 9     | 1           | 4       | 3       | 13        |
| 5   | 2019-09-02T00:00:00.000Z | 9     | 2           | 2       | 4       | 34        |
| 6   | 2019-09-02T00:00:00.000Z | 9     | 3           | 6       | 5       | 35        |
| 7   | 2019-09-03T00:00:00.000Z | 9     | 1           | 5       | 6       | 36        |
| 8   | 2019-09-03T00:00:00.000Z | 9     | 2           | 13      | 7       | 37        |
| 9   | 2019-09-03T00:00:00.000Z | 9     | 3           | 6       | 8       | 38        |
| 10  | 2019-09-04T00:00:00.000Z | 9     | 1           | 9       | 9       | 39        |
| 11  | 2019-09-04T00:00:00.000Z | 9     | 2           | 10      | 10      | 40        |
| 12  | 2019-09-04T00:00:00.000Z | 9     | 3           | 3       | 11      | 41        |
| 13  | 2019-09-05T00:00:00.000Z | 9     | 1           | 3       | 13      | 43        |
| 14  | 2019-09-05T00:00:00.000Z | 9     | 2           | 11      | 1       | 47        |
| 15  | 2019-09-05T00:00:00.000Z | 9     | 3           | 5       | 6       | 36        |
| 16  | 2019-08-30T00:00:00.000Z | 9     | 1           | 2       | 4       | 34        |
| 17  | 2019-08-30T00:00:00.000Z | 9     | 2           | 8       | 2       | 13        |
| 18  | 2019-08-30T00:00:00.000Z | 9     | 3           | 6       | 5       | 35        |
| 19  | 2019-08-30T00:00:00.000Z | 9     | 4           | 10      | 1       | 47        |
| 20  | 2019-09-03T00:00:00.000Z | 9     | 4           | 10      | 10      | 40        |
| 21  | 2019-08-30T00:00:00.000Z | 8     | 1           | 7       | 9       | 53        |
| 22  | 2019-08-30T00:00:00.000Z | 8     | 2           | 7       | 9       | 53        |
| 23  | 2019-08-30T00:00:00.000Z | 8     | 3           | 8       | 2       | 38        |
| 24  | 2019-08-30T00:00:00.000Z | 8     | 4           | 11      | 1       | 43        |
| 25  | 2019-08-30T00:00:00.000Z | 8     | 5           | 8       | 3       | 39        |
| 26  | 2019-09-01T00:00:00.000Z | 8     | 2           | 2       | 4       | 34        |
| 27  | 2019-09-01T00:00:00.000Z | 8     | 3           | 6       | 5       | 35        |
| 28  | 2019-09-01T00:00:00.000Z | 8     | 4           | 12      | 6       | 36        |
| 29  | 2019-09-01T00:00:00.000Z | 8     | 5           | 13      | 7       | 37        |
| 30  | 2019-09-02T00:00:00.000Z | 8     | 3           | 6       | 8       | 38        |
| 31  | 2019-09-02T00:00:00.000Z | 8     | 4           | 7       | 9       | 53        |
| 32  | 2019-09-03T00:00:00.000Z | 8     | 1           | 10      | 10      | 40        |
| 33  | 2019-09-03T00:00:00.000Z | 8     | 2           | 7       | 9       | 53        |
| 34  | 2019-09-03T00:00:00.000Z | 8     | 3           | 7       | 9       | 53        |
| 35  | 2019-09-04T00:00:00.000Z | 8     | 1           | 1       | 11      | 4         |
| 36  | 2019-09-04T00:00:00.000Z | 8     | 2           | 1       | 12      | 42        |
| 37  | 2019-09-04T00:00:00.000Z | 8     | 3           | 3       | 13      | 43        |
| 38  | 2019-09-04T00:00:00.000Z | 8     | 4           | 8       | 2       | 42        |
| 39  | 2019-09-04T00:00:00.000Z | 8     | 5           | 11      | 1       | 43        |
| 40  | 2019-09-05T00:00:00.000Z | 8     | 2           | 11      | 1       | 43        |
| 41  | 2019-09-03T00:00:00.000Z | 7     | 1           | 8       | 2       | 42        |
| 42  | 2019-09-03T00:00:00.000Z | 7     | 2           | 4       | 3       | 13        |
| 43  | 2019-09-03T00:00:00.000Z | 7     | 3           | 15      | 10      | 40        |
| 44  | 2019-09-02T00:00:00.000Z | 7     | 2           | 6       | 5       | 35        |

```sql
SELECT Timepair.id "timepair.id", start_pair, end_pair,
    Schedule.id "schedule.id", date, class, number_pair, teacher, subject, classroom
FROM Timepair
    LEFT JOIN Schedule ON Schedule.number_pair = Timepair.id;
```

| timepair.id | start_pair | end_pair | schedule.id | date                     | class | number_pair | teacher | subject | classroom |
| ----------- | ---------- | -------- | ----------- | ------------------------ | ----- | ----------- | ------- | ------- | --------- |
| 1           | 08:30:00   | 09:15:00 | 41          | 2019-09-03T00:00:00.000Z | 7     | 1           | 8       | 2       | 42        |
| 1           | 08:30:00   | 09:15:00 | 35          | 2019-09-04T00:00:00.000Z | 8     | 1           | 1       | 11      | 4         |
| 1           | 08:30:00   | 09:15:00 | 32          | 2019-09-03T00:00:00.000Z | 8     | 1           | 10      | 10      | 40        |
| 1           | 08:30:00   | 09:15:00 | 21          | 2019-08-30T00:00:00.000Z | 8     | 1           | 7       | 9       | 53        |
| 1           | 08:30:00   | 09:15:00 | 16          | 2019-08-30T00:00:00.000Z | 9     | 1           | 2       | 4       | 34        |
| 1           | 08:30:00   | 09:15:00 | 13          | 2019-09-05T00:00:00.000Z | 9     | 1           | 3       | 13      | 43        |
| 1           | 08:30:00   | 09:15:00 | 10          | 2019-09-04T00:00:00.000Z | 9     | 1           | 9       | 9       | 39        |
| 1           | 08:30:00   | 09:15:00 | 7           | 2019-09-03T00:00:00.000Z | 9     | 1           | 5       | 6       | 36        |
| 1           | 08:30:00   | 09:15:00 | 4           | 2019-09-02T00:00:00.000Z | 9     | 1           | 4       | 3       | 13        |
| 1           | 08:30:00   | 09:15:00 | 1           | 2019-09-01T00:00:00.000Z | 9     | 1           | 11      | 1       | 47        |
| 2           | 09:20:00   | 10:05:00 | 44          | 2019-09-02T00:00:00.000Z | 7     | 2           | 6       | 5       | 35        |
| 2           | 09:20:00   | 10:05:00 | 42          | 2019-09-03T00:00:00.000Z | 7     | 2           | 4       | 3       | 13        |
| 2           | 09:20:00   | 10:05:00 | 40          | 2019-09-05T00:00:00.000Z | 8     | 2           | 11      | 1       | 43        |
| 2           | 09:20:00   | 10:05:00 | 36          | 2019-09-04T00:00:00.000Z | 8     | 2           | 1       | 12      | 42        |
| 2           | 09:20:00   | 10:05:00 | 33          | 2019-09-03T00:00:00.000Z | 8     | 2           | 7       | 9       | 53        |
| 2           | 09:20:00   | 10:05:00 | 26          | 2019-09-01T00:00:00.000Z | 8     | 2           | 2       | 4       | 34        |
| 2           | 09:20:00   | 10:05:00 | 22          | 2019-08-30T00:00:00.000Z | 8     | 2           | 7       | 9       | 53        |
| 2           | 09:20:00   | 10:05:00 | 17          | 2019-08-30T00:00:00.000Z | 9     | 2           | 8       | 2       | 13        |
| 2           | 09:20:00   | 10:05:00 | 14          | 2019-09-05T00:00:00.000Z | 9     | 2           | 11      | 1       | 47        |
| 2           | 09:20:00   | 10:05:00 | 11          | 2019-09-04T00:00:00.000Z | 9     | 2           | 10      | 10      | 40        |
| 2           | 09:20:00   | 10:05:00 | 8           | 2019-09-03T00:00:00.000Z | 9     | 2           | 13      | 7       | 37        |
| 2           | 09:20:00   | 10:05:00 | 5           | 2019-09-02T00:00:00.000Z | 9     | 2           | 2       | 4       | 34        |
| 2           | 09:20:00   | 10:05:00 | 2           | 2019-09-01T00:00:00.000Z | 9     | 2           | 8       | 2       | 13        |
| 3           | 10:15:00   | 11:00:00 | 43          | 2019-09-03T00:00:00.000Z | 7     | 3           | 15      | 10      | 40        |
| 3           | 10:15:00   | 11:00:00 | 37          | 2019-09-04T00:00:00.000Z | 8     | 3           | 3       | 13      | 43        |
| 3           | 10:15:00   | 11:00:00 | 34          | 2019-09-03T00:00:00.000Z | 8     | 3           | 7       | 9       | 53        |
| 3           | 10:15:00   | 11:00:00 | 30          | 2019-09-02T00:00:00.000Z | 8     | 3           | 6       | 8       | 38        |
| 3           | 10:15:00   | 11:00:00 | 27          | 2019-09-01T00:00:00.000Z | 8     | 3           | 6       | 5       | 35        |
| 3           | 10:15:00   | 11:00:00 | 23          | 2019-08-30T00:00:00.000Z | 8     | 3           | 8       | 2       | 38        |
| 3           | 10:15:00   | 11:00:00 | 18          | 2019-08-30T00:00:00.000Z | 9     | 3           | 6       | 5       | 35        |
| 3           | 10:15:00   | 11:00:00 | 15          | 2019-09-05T00:00:00.000Z | 9     | 3           | 5       | 6       | 36        |
| 3           | 10:15:00   | 11:00:00 | 12          | 2019-09-04T00:00:00.000Z | 9     | 3           | 3       | 11      | 41        |
| 3           | 10:15:00   | 11:00:00 | 9           | 2019-09-03T00:00:00.000Z | 9     | 3           | 6       | 8       | 38        |
| 3           | 10:15:00   | 11:00:00 | 6           | 2019-09-02T00:00:00.000Z | 9     | 3           | 6       | 5       | 35        |
| 3           | 10:15:00   | 11:00:00 | 3           | 2019-09-01T00:00:00.000Z | 9     | 3           | 4       | 3       | 13        |
| 4           | 11:05:00   | 11:50:00 | 38          | 2019-09-04T00:00:00.000Z | 8     | 4           | 8       | 2       | 42        |
| 4           | 11:05:00   | 11:50:00 | 31          | 2019-09-02T00:00:00.000Z | 8     | 4           | 7       | 9       | 53        |
| 4           | 11:05:00   | 11:50:00 | 28          | 2019-09-01T00:00:00.000Z | 8     | 4           | 12      | 6       | 36        |
| 4           | 11:05:00   | 11:50:00 | 24          | 2019-08-30T00:00:00.000Z | 8     | 4           | 11      | 1       | 43        |
| 4           | 11:05:00   | 11:50:00 | 20          | 2019-09-03T00:00:00.000Z | 9     | 4           | 10      | 10      | 40        |
| 4           | 11:05:00   | 11:50:00 | 19          | 2019-08-30T00:00:00.000Z | 9     | 4           | 10      | 1       | 47        |
| 5           | 12:50:00   | 13:35:00 | 39          | 2019-09-04T00:00:00.000Z | 8     | 5           | 11      | 1       | 43        |
| 5           | 12:50:00   | 13:35:00 | 29          | 2019-09-01T00:00:00.000Z | 8     | 5           | 13      | 7       | 37        |
| 5           | 12:50:00   | 13:35:00 | 25          | 2019-08-30T00:00:00.000Z | 8     | 5           | 8       | 3       | 39        |
| 6           | 13:40:00   | 14:25:00 | null        | null                     | null  | null        | null    | null    | null      |
| 7           | 14:35:00   | 15:20:00 | null        | null                     | null  | null        | null    | null    | null      |
| 8           | 15:25:00   | 16:10:00 | null        | null                     | null  | null        | null    | null    | null      |

En el resultado aparecen los ocho timbres, tal y como promete la combinación izquierda. Pero han salido 47 filas, no 8: 44 filas para las clases de `Schedule` y otras 3 para los timbres sin clases.

La combinación no se limita a completar la tabla izquierda: recorre todos los pares de filas que cumplen la condición. Un mismo número de hora de clase aparece muchas veces en el horario de clases (en días distintos y en grupos distintos), y cada coincidencia genera una fila aparte. Si la clave de la tabla derecha no es única, el resultado tendrá más filas que la tabla izquierda.

Al final del resultado hay filas en las que todas las columnas de la clase son `NULL`. Son los timbres para los que no se ha encontrado ninguna clase: no tienen coincidencia, pero la fila de la tabla izquierda tiene que aparecer igualmente en el resultado.

### Filas sin coincidencia

Sobre estos `NULL` se apoya el truco práctico más habitual: encontrar los registros que no tienen coincidencia. Basta con quedarse solo con las filas en las que la clave de la tabla derecha está vacía:

```sql
SELECT Timepair.id, start_pair, end_pair
FROM Timepair
    LEFT JOIN Schedule ON Schedule.number_pair = Timepair.id
WHERE Schedule.number_pair IS NULL;
```

| id  | start_pair | end_pair |
| --- | ---------- | -------- |
| 6   | 13:40:00   | 14:25:00 |
| 7   | 14:35:00   | 15:20:00 |
| 8   | 15:25:00   | 16:10:00 |

Quedan tres timbres a los que no se ha asignado ninguna clase.

Una combinación de la que solo se conservan las filas sin coincidencia se llama **anti-join** (`ANTI JOIN`). No tiene sintaxis propia: tanto en MySQL como en PostgreSQL se escribe justo así, con una combinación y la condición `IS NULL`.

## Combinación externa derecha (RIGHT OUTER JOIN)

Es el reflejo de la izquierda: en el resultado entran obligatoriamente todas las filas de la tabla derecha, y las columnas que faltan de la izquierda se rellenan con `NULL`.

```sql
SELECT Timepair.id "timepair.id", start_pair, end_pair,
    Schedule.id "schedule.id", date, class, number_pair, teacher, subject, classroom
FROM Timepair
    RIGHT JOIN Schedule ON Schedule.number_pair = Timepair.id;
```

El resultado tiene 44 filas, exactamente tantas como registros hay en `Schedule`, y ninguna fila con `NULL`. Es decir, coincide por completo con la combinación interna.

Esto ocurre porque cada clase hace referencia a un timbre que existe: en la tabla derecha simplemente no hay filas sin coincidencia. El tipo de combinación fija la regla, pero lo que acaba en el resultado lo deciden los datos.

## Combinación externa completa (FULL OUTER JOIN)

Devuelve todas las filas de ambas tablas. Las filas que tienen coincidencia se unen, y las filas sin coincidencia de la tabla izquierda y de la derecha entran en el resultado con `NULL` en lugar de la otra mitad.

El resultado de una combinación completa se compone de tres partes:

- las filas que entran en la combinación interna (`INNER JOIN`);
- las filas de la tabla izquierda que no tienen coincidencia;
- las filas de la tabla derecha que no tienen coincidencia.

**PostgreSQL**

```sql
SELECT Timepair.id "timepair.id", start_pair, end_pair,
    Schedule.id "schedule.id", date, class, number_pair, teacher, subject, classroom
FROM Timepair
    FULL OUTER JOIN Schedule ON Schedule.number_pair = Timepair.id;
```

Con los datos de esta base, el resultado coincide con el de la combinación izquierda, las mismas 47 filas: aquí solo hay filas sin coincidencia en la izquierda.

**MySQL**

MySQL no admite `FULL OUTER JOIN`, pero el mismo resultado se puede montar a mano: tomar la combinación izquierda y añadirle las filas de la tabla derecha que no tienen coincidencia.

```sql
SELECT campos_tablas
FROM tabla_izquierda
    LEFT JOIN tabla_derecha ON tabla_derecha.clave = tabla_izquierda.clave

UNION ALL

SELECT campos_tablas
FROM tabla_izquierda
    RIGHT JOIN tabla_derecha ON tabla_derecha.clave = tabla_izquierda.clave
WHERE tabla_izquierda.clave IS NULL;
```

- `campos_tablas` — las columnas que entran en el resultado. En las dos partes debe haber el mismo número
  y en el mismo orden.
- `tabla_izquierda` — la tabla izquierda de la combinación: de ella entran en el resultado también las filas
  sin coincidencia.
- `tabla_derecha` — la tabla derecha de la combinación: de ella también entran en el resultado las filas
  sin coincidencia.
- `tabla_izquierda.clave` — la columna de la tabla izquierda con la que se busca la coincidencia. En la segunda
  parte, `IS NULL` sobre ella deja solo las filas de la tabla derecha que no tienen
  coincidencia.
- `tabla_derecha.clave` — la columna de la tabla derecha cuyo valor debe coincidir con la clave de la izquierda.

La condición de la segunda parte es obligatoria: sin ella, las filas con coincidencia aparecerían dos veces en el resultado.

## Todos los tipos de combinación de tablas

| Tipo de join      | Resultado                             | Filas en el ejemplo |
| ----------------- | ------------------------------------- | ------------------: |
| `LEFT JOIN`       | Todas las filas de la tabla izquierda |                   4 |
| `INNER JOIN`      | Solo las filas que coinciden          |                   3 |
| `RIGHT JOIN`      | Todas las filas de la tabla derecha   |                   4 |
| `FULL JOIN`       | Todas las filas de ambas tablas       |                   5 |
| `LEFT ANTI JOIN`  | Tabla izquierda sin coincidencias     |                   1 |
| `RIGHT ANTI JOIN` | Tabla derecha sin coincidencias       |                   1 |
| `FULL ANTI JOIN`  | Todo menos las filas que coinciden    |                   2 |

Ponte a prueba. La tabla izquierda tiene 8 filas. ¿Cuántas filas devolverá un `LEFT JOIN` con la tabla derecha?

1. **Respuesta correcta:** Ocho o más: depende de cuántas coincidencias se encuentren — Cada fila de la tabla izquierda entrará sí o sí en el resultado, pero una fila que tenga varias coincidencias en la tabla derecha generará varias filas.

2. Exactamente ocho: la combinación izquierda devuelve todas las filas de la tabla izquierda — Es cierto que las ocho filas entrarán en el resultado, pero una fila con varias coincidencias se multiplicará y habrá más de ocho filas.

3. Como mucho ocho: las filas sobrantes de la tabla derecha se descartan — Solo se descartan las filas de la tabla derecha que no tienen coincidencia. Las coincidencias no se descartan: cada una genera una fila aparte en el resultado.
