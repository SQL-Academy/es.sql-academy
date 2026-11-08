---
meta:
    title: "Particiones en las funciones de ventana"
    description: "Particiones en las funciones de ventana de SQL. Particiones por varias columnas. Sintaxis de las particiones."
---

# Particiones en las funciones de ventana

En el <a href="https://sql-academy.org/es/guide/windows-functions" target="_blank">artículo anterior</a> ya mencionamos brevemente
qué son las particiones y cómo se usan en las funciones de ventana. Ha llegado el momento de verlas con más detalle 🤓.

## Qué es una partición

> Las particiones son subconjuntos de filas que se forman para una función de ventana a partir de una o varias columnas de la tabla.

Sirven para segmentar los datos y permiten hacer un análisis más detallado y
cálculos como agregaciones o rankings dentro de cada uno de esos grupos.

Por ejemplo, si dividimos en particiones por tipo una tabla con los precios de los alojamientos,
podemos calcular en una columna aparte el precio medio de cada tipo de alojamiento.

![Esquema de división en particiones](https://sql-academy.org/static/guidePage/windows-functions/3_es.png "Esquema de división en particiones")

## Uso de particiones en SQL

Para usar una partición junto con una función de ventana, hay que seguir esta
sintaxis:

```sql
SELECT funcion_ventana(campo_tabla)
OVER (
    PARTITION BY columna_particion [, ...]
)
```

- `funcion_ventana` — la función que se calcula sobre la ventana, por ejemplo `AVG` o `SUM`.
- `campo_tabla` — la columna cuyos valores se pasan a la función, por ejemplo `price` en `AVG(price)`.
- `columna_particion` — la columna por la que las filas se dividen en particiones: las filas con el mismo
  valor van a la misma. Puedes indicar varias columnas separadas por comas.

### Ejemplo de uso

Veamos ahora con un ejemplo sencillo cómo se usa una partición junto con una función de ventana.

Diagrama ER de la base de datos Airbnb: [abrir en SQL Academy](https://sql-academy.org/es/guide/partitions).

Para ello, tomemos la tabla `Rooms`, en concreto las columnas `home_type` y `price`:

```sql
SELECT home_type, price FROM Rooms;
```

| home_type       | price |
| --------------- | ----- |
| Private room    | 149   |
| Entire home/apt | 225   |
| Private room    | 150   |
| Entire home/apt | 89    |
| Entire home/apt | 80    |
| Entire home/apt | 200   |
| Private room    | 60    |
| Private room    | 79    |
| Private room    | 79    |
| Entire home/apt | 150   |
| Entire home/apt | 135   |
| Private room    | 85    |
| Private room    | 89    |
| Private room    | 85    |
| Entire home/apt | 120   |
| Entire home/apt | 140   |
| Entire home/apt | 215   |
| Private room    | 140   |
| Entire home/apt | 99    |
| Entire home/apt | 190   |
| Entire home/apt | 299   |
| Private room    | 130   |
| Private room    | 80    |
| Private room    | 110   |
| Entire home/apt | 120   |
| Private room    | 60    |
| Private room    | 80    |
| Entire home/apt | 150   |
| Private room    | 44    |
| Entire home/apt | 180   |
| Private room    | 50    |
| Private room    | 52    |
| Private room    | 55    |
| Private room    | 50    |
| Private room    | 70    |
| Private room    | 89    |
| Private room    | 35    |
| Entire home/apt | 85    |
| Private room    | 150   |
| Shared room     | 40    |
| Private room    | 68    |
| Entire home/apt | 120   |
| Private room    | 120   |
| Private room    | 135   |
| Entire home/apt | 150   |
| Entire home/apt | 150   |
| Private room    | 130   |
| Entire home/apt | 110   |
| Entire home/apt | 115   |
| Private room    | 80    |

Podemos ver que todos los alojamientos en alquiler se dividen en 3 categorías: «Private room», «Entire home/apt» y «Shared room».

Cada categoría de alojamiento tiene su propio rango de precios.
Para saber el precio medio de una categoría concreta y compararlo con el precio actual, las funciones de ventana vienen como anillo al dedo.

Para ello, añadimos a nuestra tabla de resultados otra columna, `avg_price`, que calculará el precio medio por categoría. Quedaría así:

```sql
SELECT
    home_type, price,
    AVG(price) OVER (PARTITION BY home_type) AS avg_price
FROM Rooms
```

| home_type       | price | avg_price |
| --------------- | ----- | --------- |
| Entire home/apt | 225   | 148.6667  |
| Entire home/apt | 180   | 148.6667  |
| Entire home/apt | 150   | 148.6667  |
| Entire home/apt | 85    | 148.6667  |
| Entire home/apt | 120   | 148.6667  |
| Entire home/apt | 120   | 148.6667  |
| Entire home/apt | 299   | 148.6667  |
| Entire home/apt | 190   | 148.6667  |
| Entire home/apt | 99    | 148.6667  |
| Entire home/apt | 215   | 148.6667  |
| Entire home/apt | 140   | 148.6667  |
| Entire home/apt | 120   | 148.6667  |
| Entire home/apt | 150   | 148.6667  |
| Entire home/apt | 135   | 148.6667  |
| Entire home/apt | 150   | 148.6667  |
| Entire home/apt | 110   | 148.6667  |
| Entire home/apt | 115   | 148.6667  |
| Entire home/apt | 200   | 148.6667  |
| Entire home/apt | 150   | 148.6667  |
| Entire home/apt | 80    | 148.6667  |
| Entire home/apt | 89    | 148.6667  |
| Private room    | 68    | 89.4286   |
| Private room    | 50    | 89.4286   |
| Private room    | 70    | 89.4286   |
| Private room    | 80    | 89.4286   |
| Private room    | 89    | 89.4286   |
| Private room    | 149   | 89.4286   |
| Private room    | 35    | 89.4286   |
| Private room    | 150   | 89.4286   |
| Private room    | 130   | 89.4286   |
| Private room    | 120   | 89.4286   |
| Private room    | 135   | 89.4286   |
| Private room    | 130   | 89.4286   |
| Private room    | 150   | 89.4286   |
| Private room    | 60    | 89.4286   |
| Private room    | 79    | 89.4286   |
| Private room    | 79    | 89.4286   |
| Private room    | 85    | 89.4286   |
| Private room    | 89    | 89.4286   |
| Private room    | 85    | 89.4286   |
| Private room    | 140   | 89.4286   |
| Private room    | 55    | 89.4286   |
| Private room    | 80    | 89.4286   |
| Private room    | 110   | 89.4286   |
| Private room    | 60    | 89.4286   |
| Private room    | 80    | 89.4286   |
| Private room    | 44    | 89.4286   |
| Private room    | 50    | 89.4286   |
| Private room    | 52    | 89.4286   |
| Shared room     | 40    | 40        |

¿Qué ocurre exactamente en la línea que hemos añadido?

- `PARTITION BY home_type` divide todos los registros en particiones distintas según los valores únicos de la columna `home_type`.
- Después, para cada registro, `AVG(price)` calcula el precio medio (`price`) dentro de su partición (`home_type`).

El resultado de esta parte de la consulta es la columna `avg_price`,
en la que, para cada registro, aparece el precio medio de su categoría de alojamiento (`home_type`).

## Particiones por varias columnas

También se puede particionar por varias columnas. Esto permite crear segmentos de análisis más complejos y precisos.

Por ejemplo, para nuestra tabla `Rooms` podemos crear particiones a partir de 2 columnas: la categoría de alojamiento
`home_type` y si el alojamiento tiene televisor, `has_tv`.

Ejemplo de consulta con particiones por dos columnas:

```sql
SELECT
    home_type, has_tv, price,
    AVG(price) OVER (PARTITION BY home_type, has_tv) AS avg_price
    FROM Rooms
```

| home_type       | has_tv | price | avg_price |
| --------------- | ------ | ----- | --------- |
| Entire home/apt | 0      | 225   | 170       |
| Entire home/apt | 0      | 180   | 170       |
| Entire home/apt | 0      | 80    | 170       |
| Entire home/apt | 0      | 200   | 170       |
| Entire home/apt | 0      | 150   | 170       |
| Entire home/apt | 0      | 150   | 170       |
| Entire home/apt | 0      | 190   | 170       |
| Entire home/apt | 0      | 215   | 170       |
| Entire home/apt | 0      | 140   | 170       |
| Entire home/apt | 1      | 99    | 132.6667  |
| Entire home/apt | 1      | 85    | 132.6667  |
| Entire home/apt | 1      | 150   | 132.6667  |
| Entire home/apt | 1      | 120   | 132.6667  |
| Entire home/apt | 1      | 120   | 132.6667  |
| Entire home/apt | 1      | 299   | 132.6667  |
| Entire home/apt | 1      | 120   | 132.6667  |
| Entire home/apt | 1      | 135   | 132.6667  |
| Entire home/apt | 1      | 150   | 132.6667  |
| Entire home/apt | 1      | 110   | 132.6667  |
| Entire home/apt | 1      | 89    | 132.6667  |
| Entire home/apt | 1      | 115   | 132.6667  |
| Private room    | 0      | 85    | 78.5455   |
| Private room    | 0      | 35    | 78.5455   |
| Private room    | 0      | 150   | 78.5455   |
| Private room    | 0      | 55    | 78.5455   |
| Private room    | 0      | 52    | 78.5455   |
| Private room    | 0      | 50    | 78.5455   |
| Private room    | 0      | 68    | 78.5455   |
| Private room    | 0      | 60    | 78.5455   |
| Private room    | 0      | 135   | 78.5455   |
| Private room    | 0      | 85    | 78.5455   |
| Private room    | 0      | 89    | 78.5455   |
| Private room    | 1      | 120   | 96.4706   |
| Private room    | 1      | 80    | 96.4706   |
| Private room    | 1      | 149   | 96.4706   |
| Private room    | 1      | 130   | 96.4706   |
| Private room    | 1      | 89    | 96.4706   |
| Private room    | 1      | 70    | 96.4706   |
| Private room    | 1      | 50    | 96.4706   |
| Private room    | 1      | 44    | 96.4706   |
| Private room    | 1      | 80    | 96.4706   |
| Private room    | 1      | 60    | 96.4706   |
| Private room    | 1      | 110   | 96.4706   |
| Private room    | 1      | 80    | 96.4706   |
| Private room    | 1      | 130   | 96.4706   |
| Private room    | 1      | 140   | 96.4706   |
| Private room    | 1      | 79    | 96.4706   |
| Private room    | 1      | 79    | 96.4706   |
| Private room    | 1      | 150   | 96.4706   |
| Shared room     | 1      | 40    | 40        |

Aquí, `PARTITION BY home_type, has_tv` crea particiones únicas para cada combinación de `home_type` y `has_tv`,
lo que permite calcular el precio medio de la categoría de alojamiento actual con o sin televisor.

![Particiones por 2 columnas](https://sql-academy.org/static/guidePage/partitions/2-columns-partition_es.png "Particiones por 2 columnas")
