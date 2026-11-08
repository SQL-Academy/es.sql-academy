---
meta:
    title: "Subconsultas de varias columnas"
    description: "Subconsultas de varias columnas en SQL, subconsultas con una tabla arbitraria y comparación por varias columnas en SQL."
---

# Subconsultas de varias columnas

Hasta ahora solo hemos visto subconsultas que devuelven una columna. Pero también podemos trabajar con subconsultas que devuelven varias columnas y varias filas (tablas derivadas).

## Comparación por varias columnas

SQL no solo permite comparar por una columna: también permite comparar por parejas los valores de la consulta principal con los valores de la subconsulta.

Por ejemplo, si queremos obtener la información de todas las reservas en las que el precio del alojamiento en el momento de la reserva (`Reservations.price`) coincide con el precio actual del alojamiento (`Rooms.price`), podemos hacerlo así:

Diagrama ER de la base de datos Airbnb: [abrir en SQL Academy](https://sql-academy.org/es/guide/subquery-with-several-column).

```sql
SELECT * FROM Reservations
    WHERE (room_id, price) IN (SELECT id, price FROM Rooms);
```

| id  | user_id | room_id | start_date               | end_date                 | price | total |
| --- | ------- | ------- | ------------------------ | ------------------------ | ----- | ----- |
| 5   | 17      | 1       | 2019-02-02T12:00:00.000Z | 2019-02-04T12:00:00.000Z | 149   | 298   |
| 6   | 14      | 2       | 2020-03-21T09:00:00.000Z | 2020-03-23T09:00:00.000Z | 225   | 450   |
| 7   | 19      | 13      | 2020-03-21T10:00:00.000Z | 2020-04-21T10:00:00.000Z | 89    | 2759  |
| 8   | 29      | 16      | 2019-06-14T10:00:00.000Z | 2019-06-24T10:00:00.000Z | 140   | 1400  |
| 12  | 7       | 19      | 2020-05-01T10:00:00.000Z | 2020-05-02T10:00:00.000Z | 99    | 99    |
| 14  | 13      | 7       | 2019-09-13T10:00:00.000Z | 2019-09-17T10:00:00.000Z | 60    | 240   |
| 15  | 12      | 5       | 2020-05-14T10:00:00.000Z | 2020-05-15T10:00:00.000Z | 80    | 80    |
| 16  | 10      | 5       | 2020-03-26T10:00:00.000Z | 2020-03-27T10:00:00.000Z | 80    | 80    |
| 17  | 11      | 50      | 2019-11-18T11:00:00.000Z | 2019-11-25T11:00:00.000Z | 80    | 560   |
| 19  | 28      | 49      | 2020-04-01T11:00:00.000Z | 2020-04-02T11:00:00.000Z | 115   | 115   |
| 20  | 1       | 49      | 2020-06-01T10:00:00.000Z | 2020-06-11T10:00:00.000Z | 115   | 1150  |
| 21  | 2       | 48      | 2019-11-07T10:00:00.000Z | 2019-11-10T10:00:00.000Z | 110   | 330   |
| 22  | 12      | 32      | 2020-01-14T13:00:00.000Z | 2020-01-18T13:00:00.000Z | 52    | 208   |
| 23  | 12      | 32      | 2019-09-17T13:00:00.000Z | 2019-09-18T13:00:00.000Z | 52    | 52    |
| 24  | 7       | 19      | 2020-01-08T13:00:00.000Z | 2020-01-11T13:00:00.000Z | 99    | 297   |
| 25  | 18      | 19      | 2019-11-01T10:00:00.000Z | 2019-11-16T10:00:00.000Z | 99    | 1485  |
| 26  | 21      | 17      | 2019-11-03T09:00:00.000Z | 2019-11-05T09:00:00.000Z | 215   | 430   |
| 27  | 31      | 25      | 2020-04-20T09:00:00.000Z | 2020-04-22T09:00:00.000Z | 120   | 240   |
| 28  | 21      | 14      | 2020-02-08T10:00:00.000Z | 2020-02-12T10:00:00.000Z | 85    | 340   |
| 29  | 21      | 39      | 2019-12-08T10:00:00.000Z | 2019-12-09T10:00:00.000Z | 150   | 150   |

En este ejemplo, la subconsulta devuelve una tabla con los identificadores de los alojamientos y su precio actual:

```sql
SELECT id, price FROM Rooms
```

| id  | price |
| --- | ----- |
| 1   | 149   |
| 2   | 225   |
| 3   | 150   |
| 4   | 89    |
| 5   | 80    |
| 6   | 200   |
| 7   | 60    |
| 8   | 79    |
| 9   | 79    |
| 10  | 150   |
| 11  | 135   |
| 12  | 85    |
| 13  | 89    |
| 14  | 85    |
| 15  | 120   |
| 16  | 140   |
| 17  | 215   |
| 18  | 140   |
| 19  | 99    |
| 20  | 190   |
| 21  | 299   |
| 22  | 130   |
| 23  | 80    |
| 24  | 110   |
| 25  | 120   |
| 26  | 60    |
| 27  | 80    |
| 28  | 150   |
| 29  | 44    |
| 30  | 180   |
| 31  | 50    |
| 32  | 52    |
| 33  | 55    |
| 34  | 50    |
| 35  | 70    |
| 36  | 89    |
| 37  | 35    |
| 38  | 85    |
| 39  | 150   |
| 40  | 40    |
| 41  | 68    |
| 42  | 120   |
| 43  | 120   |
| 44  | 135   |
| 45  | 150   |
| 46  | 150   |
| 47  | 130   |
| 48  | 110   |
| 49  | 115   |
| 50  | 80    |

Y después, con esta tabla, limitamos todas las reservas a aquellas en las que la pareja de valores `room_id` y `price` aparece en la tabla de la subconsulta.

Esta misma solución se podría hacer sin comparar por varias columnas, pero sería más larga:

```sql
SELECT Reservations.* FROM Reservations
INNER JOIN Rooms
ON Reservations.room_id = Rooms.id
WHERE Reservations.price = Rooms.price;
```
