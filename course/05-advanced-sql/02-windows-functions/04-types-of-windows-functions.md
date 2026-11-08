---
meta:
    title: "Principales funciones de ventana"
    description: "Las principales funciones de ventana en SQL: de agregación, de ranking y de desplazamiento. Descubre cómo usar funciones de agregación como SUM, COUNT, AVG, MAX y MIN para calcular valores totales. Las funciones de ranking, como ROW_NUMBER, RANK y DENSE_RANK, permiten clasificar los valores de la ventana. Las funciones de desplazamiento, como LAG, LEAD, FIRST_VALUE y LAST_VALUE, permiten acceder a los datos de las filas anteriores y siguientes de la ventana."
---

# Principales funciones de ventana

En los artículos anteriores vimos cómo funcionan las funciones de ventana y conocimos el concepto de ventana de datos que se pasa a una función de ventana. Ha llegado el momento de ver qué tipos de funciones de ventana existen.

## Tipos de funciones de ventana

![Categorías de las funciones de ventana](https://sql-academy.org/static/guidePage/types-of-windows-functions/categories_of_windows_functions_es.png "Categorías de las funciones de ventana")

Las funciones de ventana se pueden dividir en 3 grupos:

- Funciones de ventana de agregación
- Funciones de ventana de ranking
- Funciones de ventana de desplazamiento

### Funciones de ventana de agregación

Las funciones de agregación son funciones que hacen cálculos aritméticos sobre un conjunto de datos y devuelven un valor total.

- `SUM`: calcula la suma total de los valores;
- `COUNT`: cuenta el número total de registros de una columna;
- `AVG`: calcula la media aritmética;
- `MAX`: encuentra el valor más alto;
- `MIN`: encuentra el valor más bajo.

```sql
SELECT id,
	home_type,
	price,
	SUM(price) OVER(PARTITION BY home_type) AS "Sum",
	COUNT(price) OVER(PARTITION BY home_type) AS "Count",
	AVG(price) OVER(PARTITION BY home_type) AS "Avg",
	MAX(price) OVER(PARTITION BY home_type) AS "Max",
	MIN(price) OVER(PARTITION BY home_type) AS "Min"
FROM Rooms;
```

| id  | home_type       | price | Sum  | Count | Avg      | Max | Min |
| --- | --------------- | ----- | ---- | ----- | -------- | --- | --- |
| 2   | Entire home/apt | 225   | 3122 | 21    | 148.6667 | 299 | 80  |
| 30  | Entire home/apt | 180   | 3122 | 21    | 148.6667 | 299 | 80  |
| 28  | Entire home/apt | 150   | 3122 | 21    | 148.6667 | 299 | 80  |
| 38  | Entire home/apt | 85    | 3122 | 21    | 148.6667 | 299 | 80  |
| 25  | Entire home/apt | 120   | 3122 | 21    | 148.6667 | 299 | 80  |
| 42  | Entire home/apt | 120   | 3122 | 21    | 148.6667 | 299 | 80  |
| 21  | Entire home/apt | 299   | 3122 | 21    | 148.6667 | 299 | 80  |
| 20  | Entire home/apt | 190   | 3122 | 21    | 148.6667 | 299 | 80  |
| 19  | Entire home/apt | 99    | 3122 | 21    | 148.6667 | 299 | 80  |
| 17  | Entire home/apt | 215   | 3122 | 21    | 148.6667 | 299 | 80  |
| 16  | Entire home/apt | 140   | 3122 | 21    | 148.6667 | 299 | 80  |
| 15  | Entire home/apt | 120   | 3122 | 21    | 148.6667 | 299 | 80  |
| 46  | Entire home/apt | 150   | 3122 | 21    | 148.6667 | 299 | 80  |
| 11  | Entire home/apt | 135   | 3122 | 21    | 148.6667 | 299 | 80  |
| 10  | Entire home/apt | 150   | 3122 | 21    | 148.6667 | 299 | 80  |
| 48  | Entire home/apt | 110   | 3122 | 21    | 148.6667 | 299 | 80  |
| 49  | Entire home/apt | 115   | 3122 | 21    | 148.6667 | 299 | 80  |
| 6   | Entire home/apt | 200   | 3122 | 21    | 148.6667 | 299 | 80  |
| 45  | Entire home/apt | 150   | 3122 | 21    | 148.6667 | 299 | 80  |
| 5   | Entire home/apt | 80    | 3122 | 21    | 148.6667 | 299 | 80  |
| 4   | Entire home/apt | 89    | 3122 | 21    | 148.6667 | 299 | 80  |
| 41  | Private room    | 68    | 2504 | 28    | 89.4286  | 150 | 35  |
| 34  | Private room    | 50    | 2504 | 28    | 89.4286  | 150 | 35  |
| 35  | Private room    | 70    | 2504 | 28    | 89.4286  | 150 | 35  |
| 50  | Private room    | 80    | 2504 | 28    | 89.4286  | 150 | 35  |
| 36  | Private room    | 89    | 2504 | 28    | 89.4286  | 150 | 35  |
| 1   | Private room    | 149   | 2504 | 28    | 89.4286  | 150 | 35  |
| 37  | Private room    | 35    | 2504 | 28    | 89.4286  | 150 | 35  |
| 39  | Private room    | 150   | 2504 | 28    | 89.4286  | 150 | 35  |
| 47  | Private room    | 130   | 2504 | 28    | 89.4286  | 150 | 35  |
| 43  | Private room    | 120   | 2504 | 28    | 89.4286  | 150 | 35  |
| 44  | Private room    | 135   | 2504 | 28    | 89.4286  | 150 | 35  |
| 22  | Private room    | 130   | 2504 | 28    | 89.4286  | 150 | 35  |
| 3   | Private room    | 150   | 2504 | 28    | 89.4286  | 150 | 35  |
| 7   | Private room    | 60    | 2504 | 28    | 89.4286  | 150 | 35  |
| 8   | Private room    | 79    | 2504 | 28    | 89.4286  | 150 | 35  |
| 9   | Private room    | 79    | 2504 | 28    | 89.4286  | 150 | 35  |
| 12  | Private room    | 85    | 2504 | 28    | 89.4286  | 150 | 35  |
| 13  | Private room    | 89    | 2504 | 28    | 89.4286  | 150 | 35  |
| 14  | Private room    | 85    | 2504 | 28    | 89.4286  | 150 | 35  |
| 18  | Private room    | 140   | 2504 | 28    | 89.4286  | 150 | 35  |
| 18  | Private room    | 140   | 2504 | 28    | 89.4286  | 150 | 35  |
| 33  | Private room    | 55    | 2504 | 28    | 89.4286  | 150 | 35  |
| 23  | Private room    | 80    | 2504 | 28    | 89.4286  | 150 | 35  |
| 24  | Private room    | 110   | 2504 | 28    | 89.4286  | 150 | 35  |
| 26  | Private room    | 60    | 2504 | 28    | 89.4286  | 150 | 35  |
| 27  | Private room    | 80    | 2504 | 28    | 89.4286  | 150 | 35  |
| 29  | Private room    | 44    | 2504 | 28    | 89.4286  | 150 | 35  |
| 31  | Private room    | 50    | 2504 | 28    | 89.4286  | 150 | 35  |
| 32  | Private room    | 52    | 2504 | 28    | 89.4286  | 150 | 35  |
| 40  | Shared room     | 40    | 40   | 1     | 40       | 40  | 40  |

### Funciones de ventana de ranking

Las funciones de ventana de ranking son funciones que asignan una posición (rango) a cada fila de la ventana.

En las funciones de ranking, después de la palabra clave `OVER` es obligatorio indicar la cláusula `ORDER BY`, que define la ordenación con la que se asignan los rangos.

- `ROW_NUMBER`: devuelve el número de fila y se usa para numerar;
- `RANK`: devuelve el rango de cada fila. Así es como funciona:
    - Ordenación: primero, las filas se ordenan por una o varias columnas. Estas columnas se indican en `ORDER BY`, dentro de la cláusula `OVER`.
    - Asignación de rangos: a cada fila única o grupo de filas con los mismos valores en las columnas de ordenación se le asigna un rango. El rango empieza en 1.
    - Valores iguales: si varias filas tienen los mismos valores en las columnas de ordenación, reciben el mismo rango. Por ejemplo, si dos filas ocupan el segundo puesto, las dos reciben el rango 2.
    - Salto de rangos: después de un grupo de filas con el mismo rango, el siguiente rango aumenta en el número de filas de ese grupo. Por ejemplo, si dos filas tienen el rango 2, la siguiente fila recibirá el rango 4, no el 3.
    - Continuación: el proceso se repite hasta que todas las filas del conjunto de resultados tengan un rango asignado.
- `DENSE_RANK`: también devuelve el rango de cada fila. Pero, a diferencia de `RANK`, no se salta rangos: después de un grupo de valores iguales, el rango aumenta en uno, y no en el número de filas. Por ejemplo, si dos filas tienen el rango 2, la siguiente fila recibirá el rango 3, no el 4.

```sql
SELECT id,
	home_type,
	price,
	ROW_NUMBER() OVER(PARTITION BY home_type ORDER BY price) AS "row_number",
	RANK() OVER(PARTITION BY home_type ORDER BY price) AS "rank",
	DENSE_RANK() OVER(PARTITION BY home_type ORDER BY price) AS "dense_rank"
FROM Rooms;
```

| id  | home_type       | price | row_number | rank | dense_rank |
| --- | --------------- | ----- | ---------- | ---- | ---------- |
| 5   | Entire home/apt | 80    | 1          | 1    | 1          |
| 38  | Entire home/apt | 85    | 2          | 2    | 2          |
| 4   | Entire home/apt | 89    | 3          | 3    | 3          |
| 19  | Entire home/apt | 99    | 4          | 4    | 4          |
| 48  | Entire home/apt | 110   | 5          | 5    | 5          |
| 49  | Entire home/apt | 115   | 6          | 6    | 6          |
| 25  | Entire home/apt | 120   | 7          | 7    | 7          |
| 15  | Entire home/apt | 120   | 8          | 7    | 7          |
| 42  | Entire home/apt | 120   | 9          | 7    | 7          |
| 11  | Entire home/apt | 135   | 10         | 10   | 8          |
| 16  | Entire home/apt | 140   | 11         | 11   | 9          |
| 28  | Entire home/apt | 150   | 12         | 12   | 10         |
| 10  | Entire home/apt | 150   | 13         | 12   | 10         |
| 45  | Entire home/apt | 150   | 14         | 12   | 10         |
| 46  | Entire home/apt | 150   | 15         | 12   | 10         |
| 30  | Entire home/apt | 180   | 16         | 16   | 11         |
| 20  | Entire home/apt | 190   | 17         | 17   | 12         |
| 6   | Entire home/apt | 200   | 18         | 18   | 13         |
| 17  | Entire home/apt | 215   | 19         | 19   | 14         |
| 2   | Entire home/apt | 225   | 20         | 20   | 15         |
| 21  | Entire home/apt | 299   | 21         | 21   | 16         |
| 37  | Private room    | 35    | 1          | 1    | 1          |
| 29  | Private room    | 44    | 2          | 2    | 2          |
| 34  | Private room    | 50    | 3          | 3    | 3          |
| 31  | Private room    | 50    | 4          | 3    | 3          |
| 32  | Private room    | 52    | 5          | 5    | 4          |
| 33  | Private room    | 55    | 6          | 6    | 5          |
| 26  | Private room    | 60    | 7          | 7    | 6          |
| 7   | Private room    | 60    | 8          | 7    | 6          |
| 41  | Private room    | 68    | 9          | 9    | 7          |
| 35  | Private room    | 70    | 10         | 10   | 8          |
| 8   | Private room    | 79    | 11         | 11   | 9          |
| 9   | Private room    | 79    | 12         | 11   | 9          |
| 27  | Private room    | 80    | 13         | 13   | 10         |
| 23  | Private room    | 80    | 14         | 13   | 10         |
| 50  | Private room    | 80    | 15         | 13   | 10         |
| 12  | Private room    | 85    | 16         | 16   | 11         |
| 14  | Private room    | 85    | 17         | 16   | 11         |
| 13  | Private room    | 89    | 18         | 18   | 12         |
| 36  | Private room    | 89    | 19         | 18   | 12         |
| 24  | Private room    | 110   | 20         | 20   | 13         |
| 43  | Private room    | 120   | 21         | 21   | 14         |
| 22  | Private room    | 130   | 22         | 22   | 15         |
| 47  | Private room    | 130   | 23         | 22   | 15         |
| 44  | Private room    | 135   | 24         | 24   | 16         |
| 18  | Private room    | 140   | 25         | 25   | 17         |
| 1   | Private room    | 149   | 26         | 26   | 18         |
| 3   | Private room    | 150   | 27         | 27   | 19         |
| 39  | Private room    | 150   | 28         | 27   | 19         |
| 40  | Shared room     | 40    | 1          | 1    | 1          |

### Funciones de ventana de desplazamiento

Las funciones de ventana de desplazamiento son funciones que permiten moverse por la ventana y acceder a otras filas respecto a la fila actual, así como a los valores del principio o del final de la ventana.

- `LAG`: accede a los datos de las filas anteriores de la ventana.

    Tiene tres argumentos: la columna cuyo valor hay que devolver, el número de filas que hay que desplazarse (1 por defecto) y el valor que hay que devolver si tras el desplazamiento se obtiene `NULL`.

- `LEAD`: accede a los datos de las filas siguientes. Igual que `LAG`, tiene 3 argumentos.

- `FIRST_VALUE`: devuelve el primer valor de la ventana. Recibe como argumento la columna cuyo valor hay que devolver.

- `LAST_VALUE`: devuelve el último valor de la ventana. Recibe como argumento la columna cuyo valor hay que devolver.

    > Al usar `ORDER BY`, el marco de la ventana va por defecto desde el principio de la partición hasta la fila actual (`RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`). Por eso `LAST_VALUE` devolverá el valor de la fila actual, y no el de la última fila de toda la partición. Para obtener de verdad el último valor de la partición, hay que ampliar explícitamente los límites de la ventana: `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`.

```sql
SELECT id,
	home_type,
	price,
	LAG(price) OVER(PARTITION BY home_type ORDER BY price) AS "lag",
	LAG(price, 2) OVER(PARTITION BY home_type ORDER BY price) AS "lag_2",
	LEAD(price) OVER(PARTITION BY home_type ORDER BY price) AS "lead",
	FIRST_VALUE(price) OVER(PARTITION BY home_type ORDER BY price) AS "first_value",
	LAST_VALUE(price) OVER(PARTITION BY home_type ORDER BY price ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS "last_value"
FROM Rooms;
```

| id  | home_type       | price | lag  | lag_2 | lead | first_value | last_value |
| --- | --------------- | ----- | ---- | ----- | ---- | ----------- | ---------- |
| 5   | Entire home/apt | 80    | null | null  | 85   | 80          | 299        |
| 38  | Entire home/apt | 85    | 80   | null  | 89   | 80          | 299        |
| 4   | Entire home/apt | 89    | 85   | 80    | 99   | 80          | 299        |
| 19  | Entire home/apt | 99    | 89   | 85    | 110  | 80          | 299        |
| 48  | Entire home/apt | 110   | 99   | 89    | 115  | 80          | 299        |
| 49  | Entire home/apt | 115   | 110  | 99    | 120  | 80          | 299        |
| 25  | Entire home/apt | 120   | 115  | 110   | 120  | 80          | 299        |
| 15  | Entire home/apt | 120   | 120  | 115   | 120  | 80          | 299        |
| 42  | Entire home/apt | 120   | 120  | 120   | 135  | 80          | 299        |
| 11  | Entire home/apt | 135   | 120  | 120   | 140  | 80          | 299        |
| 16  | Entire home/apt | 140   | 135  | 120   | 150  | 80          | 299        |
| 28  | Entire home/apt | 150   | 140  | 135   | 150  | 80          | 299        |
| 10  | Entire home/apt | 150   | 150  | 140   | 150  | 80          | 299        |
| 45  | Entire home/apt | 150   | 150  | 150   | 150  | 80          | 299        |
| 46  | Entire home/apt | 150   | 150  | 150   | 180  | 80          | 299        |
| 30  | Entire home/apt | 180   | 150  | 150   | 190  | 80          | 299        |
| 20  | Entire home/apt | 190   | 180  | 150   | 200  | 80          | 299        |
| 6   | Entire home/apt | 200   | 190  | 180   | 215  | 80          | 299        |
| 17  | Entire home/apt | 215   | 200  | 190   | 225  | 80          | 299        |
| 2   | Entire home/apt | 225   | 215  | 200   | 299  | 80          | 299        |
| 21  | Entire home/apt | 299   | 225  | 215   | null | 80          | 299        |
| 37  | Private room    | 35    | null | null  | 44   | 35          | 150        |
| 29  | Private room    | 44    | 35   | null  | 50   | 35          | 150        |
| 34  | Private room    | 50    | 44   | 35    | 50   | 35          | 150        |
| 31  | Private room    | 50    | 50   | 44    | 52   | 35          | 150        |
| 32  | Private room    | 52    | 50   | 50    | 55   | 35          | 150        |
| 33  | Private room    | 55    | 52   | 50    | 60   | 35          | 150        |
| 26  | Private room    | 60    | 55   | 52    | 60   | 35          | 150        |
| 7   | Private room    | 60    | 60   | 55    | 68   | 35          | 150        |
| 41  | Private room    | 68    | 60   | 60    | 70   | 35          | 150        |
| 35  | Private room    | 70    | 68   | 60    | 79   | 35          | 150        |
| 8   | Private room    | 79    | 70   | 68    | 79   | 35          | 150        |
| 9   | Private room    | 79    | 79   | 70    | 80   | 35          | 150        |
| 27  | Private room    | 80    | 79   | 79    | 80   | 35          | 150        |
| 23  | Private room    | 80    | 80   | 79    | 80   | 35          | 150        |
| 50  | Private room    | 80    | 80   | 80    | 85   | 35          | 150        |
| 12  | Private room    | 85    | 80   | 80    | 85   | 35          | 150        |
| 14  | Private room    | 85    | 85   | 80    | 89   | 35          | 150        |
| 13  | Private room    | 89    | 85   | 85    | 89   | 35          | 150        |
| 36  | Private room    | 89    | 89   | 85    | 110  | 35          | 150        |
| 24  | Private room    | 110   | 89   | 89    | 120  | 35          | 150        |
| 43  | Private room    | 120   | 110  | 89    | 130  | 35          | 150        |
| 22  | Private room    | 130   | 120  | 110   | 130  | 35          | 150        |
| 47  | Private room    | 130   | 130  | 120   | 135  | 35          | 150        |
| 44  | Private room    | 135   | 130  | 130   | 140  | 35          | 150        |
| 18  | Private room    | 140   | 135  | 130   | 149  | 35          | 150        |
| 1   | Private room    | 149   | 140  | 135   | 150  | 35          | 150        |
| 3   | Private room    | 150   | 149  | 140   | 150  | 35          | 150        |
| 39  | Private room    | 150   | 150  | 149   | null | 35          | 150        |
| 40  | Shared room     | 40    | null | null  | null | 40          | 40         |
