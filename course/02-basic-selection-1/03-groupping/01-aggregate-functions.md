---
meta:
    title: "Funciones de agregación"
    description: "Funciones de agregación en consultas SQL: sintaxis y ejemplos"
---

# Funciones de agregación

En el artículo sobre la agrupación vimos que con la cláusula `GROUP BY` se pueden usar funciones de agregación.
Vamos a verlas con más detalle 🐳.

> Una función de agregación es una función que realiza un cálculo sobre un conjunto de valores y devuelve un único valor.

## Estructura general de una consulta con función de agregación

```sql
SELECT { literal | funcion_agregacion | campo_agrupacion } [, ...]
FROM nombre_tabla
GROUP BY campo_agrupacion [, ...];
```

- `literal` — un valor fijo, por ejemplo `'text'` o `1`. Es el mismo para todos los grupos.
- `funcion_agregacion` — una función que calcula un único valor a partir de todas las filas del grupo, por
  ejemplo `AVG(price)`.
- `campo_agrupacion` — la columna por la que las filas se dividen en grupos: las filas con el mismo valor
  acaban en el mismo grupo. Puedes indicar varias columnas separadas por comas.
- `nombre_tabla` — la tabla cuyas filas se agrupan.

Por ejemplo, una consulta con la función de agregación `AVG` puede tener este aspecto:

```sql
SELECT home_type, AVG(price) as avg_price FROM Rooms
GROUP BY home_type
```

| home_type       | avg_price |
| --------------- | --------- |
| Private room    | 89.4286   |
| Entire home/apt | 148.6667  |
| Shared room     | 40        |

## Descripción de las funciones de agregación

| Función              | Descripción                     |
| :------------------- | :------------------------------ |
| `SUM(campo_tabla)`   | Devuelve la suma de los valores |
| `AVG(campo_tabla)`   | Devuelve el valor medio         |
| `COUNT(campo_tabla)` | Devuelve el número de registros |
| `MIN(campo_tabla)`   | Devuelve el valor mínimo        |
| `MAX(campo_tabla)`   | Devuelve el valor máximo        |

> Las funciones de agregación solo tienen en cuenta los valores distintos de `NULL`. La excepción es la función `COUNT(*)`.

## Ejemplos

Diagrama ER de la base de datos Airbnb: [abrir en SQL Academy](https://sql-academy.org/es/guide/aggregate-functions).

- Calculemos cuántos alojamientos hay de cada tipo y ordenemos la lista resultante de forma descendente:

    ```sql
    SELECT home_type, COUNT(*) as amount FROM Rooms
    GROUP BY home_type
    ORDER BY amount DESC
    ```

    | home_type       | amount |
    | --------------- | ------ |
    | Private room    | 28     |
    | Entire home/apt | 21     |
    | Shared room     | 1      |

- Para cada alojamiento, busquemos la fecha de salida más tardía (columna `end_date`):

    ```sql
    SELECT room_id, MAX(end_date) AS last_end_date FROM Reservations
    GROUP BY room_id
    ```

    | room_id | last_end_date            |
    | ------- | ------------------------ |
    | 1       | 2019-02-04T12:00:00.000Z |
    | 2       | 2020-03-23T09:00:00.000Z |
    | 13      | 2020-04-21T10:00:00.000Z |
    | 16      | 2019-06-24T10:00:00.000Z |
    | 21      | 2020-02-29T10:00:00.000Z |
    | 19      | 2020-05-02T10:00:00.000Z |
    | 8       | 2020-01-21T12:00:00.000Z |
    | 7       | 2019-09-17T10:00:00.000Z |
    | 5       | 2020-05-15T10:00:00.000Z |
    | 50      | 2019-11-25T11:00:00.000Z |
    | 49      | 2020-06-11T10:00:00.000Z |
    | 48      | 2019-11-10T10:00:00.000Z |
    | 32      | 2020-01-18T13:00:00.000Z |
    | 17      | 2019-11-05T09:00:00.000Z |
    | 25      | 2020-04-22T09:00:00.000Z |
    | 14      | 2020-02-12T10:00:00.000Z |
    | 39      | 2019-12-09T10:00:00.000Z |
    | 38      | 2020-03-23T10:00:00.000Z |
