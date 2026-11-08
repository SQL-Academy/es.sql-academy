---
meta:
    title: "Consultas multitabla: la cláusula JOIN"
    description: "Descripción y sintaxis de la cláusula JOIN de SQL, ejemplos de uso y ejercicios de autoevaluación"
---

# Consultas multitabla: la cláusula JOIN

## Consultas multitabla

En los artículos anteriores solo trabajábamos con una única tabla de la base de datos.
En la práctica, sin embargo, muy a menudo tienes que obtener datos de varias tablas y combinarlas de alguna manera.
En este artículo conocerás las formas principales de combinar tablas.

Por ejemplo, si queremos obtener información sobre los gastos en compras, podemos hacerlo así:

```sql
SELECT family_member, amount * unit_price AS price FROM Payments
```

| family_member | price |
| ------------- | ----- |
| 1             | 2000  |
| 2             | 2100  |
| 3             | 100   |
| 4             | 350   |
| 4             | 300   |
| 5             | 100   |
| 2             | 120   |
| 2             | 5500  |
| 5             | 230   |
| 3             | 2200  |
| 2             | 66000 |
| 1             | 40    |
| 3             | 100   |
| 3             | 1200  |

En la columna `family_member` del resultado aparecen los identificadores de los registros de la tabla `Payments`, pero para nosotros no dicen gran cosa.

En lugar de esos identificadores, sería mucho más claro mostrar los nombres de quienes hicieron las compras (la columna `member_name` de la tabla `FamilyMember`).
Precisamente para eso existen la combinación de tablas y la cláusula `JOIN`.

Diagrama ER de la base de datos Family: [abrir en SQL Academy](https://sql-academy.org/es/guide/multi-table-request-join).

## Estructura general de una consulta multitabla

```sql
SELECT campos_tablas
FROM tabla_1
[INNER | {LEFT | RIGHT | FULL} [OUTER]] JOIN tabla_2
    ON condicion_combinacion
[...]
```

- `campos_tablas` — las columnas de cualquiera de las tablas combinadas que aparecerán en el resultado.
- `tabla_1` — la primera tabla, a la que se unen las demás.
- `INNER` (palabra clave, opcional) — combinación interna: en el resultado solo aparecen las filas para las que se ha
  encontrado coincidencia. Es el tipo de combinación por defecto, así que puedes omitir
  `INNER`.
- `LEFT | RIGHT | FULL` (palabra clave, opcional) — combinación externa: izquierda, derecha o completa. Además de las filas con
  coincidencia, en el resultado aparecen las filas sin coincidencia de la tabla
  izquierda, de la derecha o de ambas.
- `OUTER` (palabra clave, opcional) — solo subraya que la combinación es externa. Se escribe después de `LEFT`, `RIGHT` o
  `FULL` y no cambia el resultado.
- `tabla_2` — la tabla que se une. Para unir más tablas, añade para cada una su propio `JOIN ... ON
    ...`.
- `condicion_combinacion` — la regla por la que las filas de las dos tablas se encuentran entre sí, por ejemplo
  `Payments.family_member = FamilyMembers.member_id`.

Veremos con más detalle en qué se diferencia la combinación interna de la externa y cómo funcionan en los siguientes artículos.

Por ahora basta con saber que, para el ejemplo de las compras, necesitamos una consulta con combinación interna, que tiene este aspecto:

```sql
SELECT family_member, member_name, amount * unit_price AS price FROM Payments
INNER JOIN FamilyMembers
    ON Payments.family_member = FamilyMembers.member_id
```

| family_member | member_name     | price |
| ------------- | --------------- | ----- |
| 1             | Headley Quincey | 2000  |
| 2             | Flavia Quincey  | 2100  |
| 3             | Andie Quincey   | 100   |
| 4             | Lela Quincey    | 350   |
| 4             | Lela Quincey    | 300   |
| 5             | Annie Quincey   | 100   |
| 2             | Flavia Quincey  | 120   |
| 2             | Flavia Quincey  | 5500  |
| 5             | Annie Quincey   | 230   |
| 3             | Andie Quincey   | 2200  |
| 2             | Flavia Quincey  | 66000 |
| 1             | Headley Quincey | 40    |
| 3             | Andie Quincey   | 100   |
| 3             | Andie Quincey   | 1200  |

En esta consulta relacionamos los registros de la tabla `Payments` con los registros de la tabla `FamilyMembers`.

Para que esa relación funcione, indicamos cómo deben encontrarse entre sí
los registros de las dos tablas. Esta condición se indica después de `ON`:

```sql
ON Payments.family_member = FamilyMembers.member_id
```

En nuestro caso, la columna `family_member` apunta al identificador de la tabla `FamilyMembers` y así permite relacionar los registros de forma unívoca.

> En la mayoría de los casos, la condición de combinación es la igualdad de columnas de las tablas (tabla_1.campo = tabla_2.campo),
> pero también puedes usar otros operadores de comparación.

## Mostrar todas las columnas de una tabla en una consulta multitabla

Antes, cuando todas las consultas se hacían sobre una sola tabla, bastaba con indicar el símbolo `*` para mostrar todas sus columnas. Ahora que puede haber varias tablas, `*` significa «mostrar todas las columnas de las tablas indicadas en `FROM`».

A veces necesitamos mostrar solo las columnas de una tabla concreta. Por ejemplo, tenemos una combinación de las tablas `Payments` y `FamilyMembers`, y en el resultado solo queremos las columnas de `FamilyMembers`. ¿Cómo se hace? ¡Muy fácil! Basta con poner el nombre de la tabla delante del símbolo `*`:

```sql
SELECT FamilyMembers.* FROM Payments
INNER JOIN FamilyMembers
    ON Payments.family_member = FamilyMembers.member_id
```

> Recuerda esta posibilidad, la necesitarás en las tareas siguientes.

Del mismo modo puedes mostrar **todas las columnas de varias tablas**:

```sql
SELECT Payments.*, FamilyMembers.* FROM Payments
INNER JOIN FamilyMembers
    ON Payments.family_member = FamilyMembers.member_id
```

> En este caso, en lugar de `Payments.*, FamilyMembers.*` puedes usar `*`, ya que en `FROM` solo aparecen estas dos tablas. El resultado es el mismo en ambos casos.

¿Y si necesitas mostrar **algunas columnas de una tabla y todas las de otra**? ¡También se puede! Vamos a mostrar las columnas `payment_id` y `family_member` de `Payments` y todas las columnas de `FamilyMembers`:

```sql
SELECT payment_id, family_member, FamilyMembers.* FROM Payments
INNER JOIN FamilyMembers
    ON Payments.family_member = FamilyMembers.member_id
```

## Alias de tablas

Cuando trabajas con consultas multitabla grandes, conviene usar alias para las tablas. No solo mejora la legibilidad del código, sino que también ayuda a evitar errores en consultas complejas.

Los alias se indican después del nombre de la tabla con la palabra clave `AS`:

```sql
SELECT id, name
FROM Passenger AS pass
```

Ahora puedes referirte a las columnas de la tabla a través del alias:

```sql
SELECT pass.id, pass.name
FROM Passenger AS pass
```

> La palabra clave `AS` es opcional, igual que en los alias de columnas.

> Una vez que le has asignado un alias a una tabla, sus columnas ya no son accesibles por su nombre original. En lugar de `<tabla>.<campo>` tienes que usar `<alias_tabla>.<campo>`.

Veamos un ejemplo con varias tablas. Supongamos que queremos mostrar los identificadores y los nombres de los pasajeros que han volado al menos una vez:

```sql
SELECT
    pass.id,
    pass.name
FROM Passenger AS pass
INNER JOIN Pass_in_trip AS pit
    ON pit.passenger = pass.id
```

En este ejemplo, a las tablas Passenger y Pass_in_trip se les asignan los alias `pass` y `pit`, respectivamente, que luego se usan para mostrar las columnas de esas tablas. Fíjate en que ambas tablas tienen una columna con el mismo nombre: `id`. Si no indicas de qué tabla hay que tomarla, el SGBD lo decidirá por ti y devolverá el valor de la **última tabla** de la cadena de JOIN. En este caso, `Pass_in_trip`.

Compáralo con la versión sin alias. La diferencia salta a la vista, ¿verdad?

```sql
SELECT
    Passenger.id,
    Passenger.name
FROM Passenger
INNER JOIN Pass_in_trip
    ON Pass_in_trip.passenger = Passenger.id
```

Al usar alias, sigue siempre estas reglas sencillas y tus consultas serán concisas y fáciles de entender:

- Usa abreviaturas lógicas (por ejemplo, las primeras letras del nombre de la tabla).
- Evita los alias demasiado cortos (de una sola letra) o poco claros.
