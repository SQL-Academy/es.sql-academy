---
meta:
    title: "Agrupación: la cláusula GROUP BY"
    description: "Estructura de una consulta SQL con la cláusula de agrupación GROUP BY, agrupación por varias columnas y ejemplos"
---

# Agrupación: la cláusula GROUP BY

Vamos a ejecutar una consulta:

```sql
SELECT id, home_type, has_tv, price FROM Rooms;
```

**MySQL**

| id  | home_type       | has_tv | price |
| --- | --------------- | ------ | ----- |
| 1   | Private room    | 1      | 149   |
| 2   | Entire home/apt | 0      | 225   |
| 3   | Private room    | 1      | 150   |
| 4   | Entire home/apt | 1      | 89    |
| 5   | Entire home/apt | 0      | 80    |
| 6   | Entire home/apt | 0      | 200   |
| 7   | Private room    | 0      | 60    |
| 8   | Private room    | 1      | 79    |
| 9   | Private room    | 1      | 79    |
| 10  | Entire home/apt | 1      | 150   |
| 11  | Entire home/apt | 1      | 135   |
| 12  | Private room    | 0      | 85    |
| 13  | Private room    | 0      | 89    |
| 14  | Private room    | 0      | 85    |
| 15  | Entire home/apt | 1      | 120   |
| 40  | Shared room     | 1      | 40    |

**PostgreSQL**

| id  | home_type       | has_tv | price |
| --- | --------------- | ------ | ----- |
| 1   | Private room    | true   | 149   |
| 2   | Entire home/apt | false  | 225   |
| 3   | Private room    | true   | 150   |
| 4   | Entire home/apt | true   | 89    |
| 5   | Entire home/apt | false  | 80    |
| 6   | Entire home/apt | false  | 200   |
| 7   | Private room    | false  | 60    |
| 8   | Private room    | true   | 79    |
| 9   | Private room    | true   | 79    |
| 10  | Entire home/apt | true   | 150   |
| 11  | Entire home/apt | true   | 135   |
| 12  | Private room    | false  | 85    |
| 13  | Private room    | false  | 89    |
| 14  | Private room    | false  | 85    |
| 15  | Entire home/apt | true   | 120   |
| 40  | Shared room     | true   | 40    |

Así obtenemos información de cada alojamiento en alquiler. Pero ¿y si no queremos información de cada registro por separado, sino de los grupos que forman?

Por ejemplo, esos grupos pueden ser los registros divididos por tipo de alojamiento:

- Shared room (habitación compartida entre varias personas)
- Private room (habitación privada entera)
- Entire home/apt (piso completo)

Estos grupos incluyen registros distintos de la tabla y, por tanto, tienen características diferentes que nos pueden resultar muy útiles.

Esa información útil sobre los grupos puede ser:

- el precio medio del alquiler de una habitación o de un alojamiento completo
- el número de alojamientos en alquiler de cada tipo

Para responder a estas y muchas otras preguntas existe la cláusula `GROUP BY`.

## Estructura general de una consulta con GROUP BY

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

Para que los registros formen grupos por tipo de alojamiento, después de `GROUP BY` tenemos que indicar `home_type`, es decir, la columna por la que se va a agrupar.

```sql
SELECT home_type FROM Rooms
GROUP BY home_type
```

| home_type       |
| --------------- |
| Private room    |
| Entire home/apt |
| Shared room     |

> Ten en cuenta que, para `GROUP BY`, todos los valores `NULL` se consideran iguales.
> Es decir, al agrupar por una columna que contiene valores `NULL`, todas esas filas acabarán en un mismo grupo.

Al usar la cláusula `GROUP BY` pasamos de trabajar con registros individuales a trabajar con los grupos que se han formado.
Por eso ya no podemos mostrar sin más cualquier columna de la fila (por ejemplo, `has_tv` o `price`), como hacíamos antes.
Y es que cada grupo puede contener varios registros, y cada uno de ellos puede tener un valor distinto en esa columna.

Con `GROUP BY` solo puedes mostrar:

- literales, es decir, valores fijos indicados explícitamente.

    Puedes mostrarlos porque son valores fijos que no dependen de nada.
    Por ejemplo:

    ```sql
    SELECT home_type, 'literal' FROM Rooms
    GROUP BY home_type
    ```

    | home_type       | literal |
    | --------------- | ------- |
    | Private room    | literal |
    | Entire home/apt | literal |
    | Shared room     | literal |

- resultados de funciones de agregación, es decir, valores calculados a partir de un conjunto de valores.

    Veremos las funciones de agregación en detalle en la siguiente lección. Pero, como ejemplo, echemos un vistazo a la función de agregación `AVG`.
    La función `AVG` recibe como argumento el nombre de la columna cuyo valor medio queremos calcular para cada grupo.

    ```sql
    SELECT home_type, AVG(price) as avg_price FROM Rooms
    GROUP BY home_type
    ```

    | home_type       | avg_price |
    | --------------- | --------- |
    | Private room    | 89.4286   |
    | Entire home/apt | 148.6667  |
    | Shared room     | 40        |

    Así, la consulta primero divide todos los registros de la tabla `Rooms` en 3 grupos según la columna `home_type`.
    Después, para cada grupo suma todos los valores de la columna `price` de las filas de ese grupo
    y divide el resultado entre el número de filas del grupo.

- columnas de agrupación.

    Puedes mostrarlos porque, dentro de un mismo grupo, las columnas por las que se ha agrupado tienen el mismo valor.

## Agrupación por 2 o más columnas

Ya hemos visto cómo se agrupan los registros de una tabla por una sola columna.
Para ilustrarlo mejor, cuando la columna de agrupación es `home_type`, se ve más o menos así:

![Agrupación por una columna](https://sql-academy.org/static/guidePage/groupping/groupping_by_1_field.png "Agrupación por una columna")

Al agrupar por 2 o más columnas, el principio es el mismo, solo que ahora los grupos formados se dividen además en grupos más pequeños
según la segunda columna de agrupación.

Ejemplo de agrupación por `home_type` y `has_tv`:

![Agrupación por dos columnas](https://sql-academy.org/static/guidePage/groupping/groupping_by_2_field.png "Agrupación por dos columnas")

¿Lo comprobamos? Al usar la cláusula `GROUP BY`, en `SELECT` podemos mostrar:

1. **Respuesta correcta:** Solo literales, resultados de funciones de agregación y columnas de agrupación — Al agrupar, en SELECT solo se pueden mostrar literales, resultados de funciones de agregación y las columnas por las que se ha agrupado.

2. Las mismas columnas que podíamos mostrar para cada fila de la tabla — Al agrupar, en SELECT solo se pueden mostrar literales, resultados de funciones de agregación y las columnas por las que se ha agrupado.

3. Solo literales y resultados de funciones de agregación — Además de literales y resultados de funciones de agregación, también puedes mostrar las columnas por las que se ha agrupado.
