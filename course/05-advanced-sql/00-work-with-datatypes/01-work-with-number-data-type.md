---
meta:
    title: "Tipo de dato numérico en SQL: funciones matemáticas, redondeo, ROUND, TRUNCATE"
    description: "Trabajo con números en SQL: funciones matemáticas ROUND, TRUNCATE, CEILING, FLOOR, ABS, SIGN. Redondeo de números y control de la precisión en MySQL y PostgreSQL."
---

# Tipo de dato numérico en SQL

Crear datos numéricos en SQL es bastante sencillo: puedes escribir un número como literal, obtenerlo de una columna de una tabla o generarlo mediante cálculos.

En los cálculos puedes usar todas las operaciones aritméticas habituales (`+`, `-`, `*`, `/` y otras) y cambiar el orden de evaluación con paréntesis.

```sql
SELECT 2 * ((22 - 16) / (2 + 1)) AS calc_example;
```

| calc_example |
| ------------ |
| 4            |

## Funciones matemáticas

Para la mayoría de los cálculos matemáticos, como elevar un número a una potencia o calcular su raíz cuadrada, SQL tiene funciones numéricas integradas. Estos son algunos ejemplos:

**MySQL**

| Nombre de la función                                                                          | Descripción                                           |
| :-------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| <a href="https://sql-academy.org/es/handbook/mysql/pow" target="_blank">`POW(num, power)`</a> | Eleva un número a la potencia indicada                |
| <a href="https://sql-academy.org/es/handbook/mysql/sqrt" target="_blank">`SQRT(num)`</a>      | Calcula la raíz cuadrada de un número                 |
| <a href="https://sql-academy.org/es/handbook/mysql/log" target="_blank">`LOG(base, num)`</a>  | Calcula el logaritmo de un número en la base indicada |
| <a href="https://sql-academy.org/es/handbook/mysql/exp" target="_blank">`EXP(num)`</a>        | Calcula e<sup>num</sup>                               |
| <a href="https://sql-academy.org/es/handbook/mysql/sin" target="_blank">`SIN(num)`</a>        | Calcula el seno de un número                          |
| <a href="https://sql-academy.org/es/handbook/mysql/cos" target="_blank">`COS(num)`</a>        | Calcula el coseno de un número                        |
| <a href="https://sql-academy.org/es/handbook/mysql/tan" target="_blank">`TAN(num)`</a>        | Calcula la tangente de un número                      |

La lista de todas las funciones numéricas, con su descripción y ejemplos, la tienes en la <a href="https://sql-academy.org/es/handbook/mysql/abs" target="_blank">Referencia SQL</a>.

**PostgreSQL**

| Nombre de la función                                                                                   | Descripción                                           |
| :----------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| <a href="https://sql-academy.org/es/handbook/postgresql/power" target="_blank">`POWER(num, power)`</a> | Eleva un número a la potencia indicada                |
| <a href="https://sql-academy.org/es/handbook/postgresql/sqrt" target="_blank">`SQRT(num)`</a>          | Calcula la raíz cuadrada de un número                 |
| <a href="https://sql-academy.org/es/handbook/postgresql/log" target="_blank">`LOG(base, num)`</a>      | Calcula el logaritmo de un número en la base indicada |
| <a href="https://sql-academy.org/es/handbook/postgresql/exp" target="_blank">`EXP(num)`</a>            | Calcula e<sup>num</sup>                               |
| <a href="https://sql-academy.org/es/handbook/postgresql/sin" target="_blank">`SIN(num)`</a>            | Calcula el seno de un número                          |
| <a href="https://sql-academy.org/es/handbook/postgresql/cos" target="_blank">`COS(num)`</a>            | Calcula el coseno de un número                        |
| <a href="https://sql-academy.org/es/handbook/postgresql/tan" target="_blank">`TAN(num)`</a>            | Calcula la tangente de un número                      |

La lista de todas las funciones numéricas, con su descripción y ejemplos, la tienes en la <a href="https://sql-academy.org/es/handbook/postgresql/ceil" target="_blank">Referencia SQL</a>.

## Redondeo de números

Al trabajar con números de coma flotante, no siempre hace falta guardar o mostrar los números con toda su precisión. Por ejemplo, las transacciones de dinero se pueden guardar con 6 decimales y mostrarse con 2, es decir, con precisión de céntimos.

**MySQL**

Para redondear datos numéricos, SQL ofrece estas 4 funciones: `CEILING`, `FLOOR`, `ROUND`, `TRUNCATE`.

Las funciones `CEILING` y `FLOOR` redondean un número al entero más cercano hacia arriba y hacia abajo, respectivamente.

```sql
SELECT CEILING(69.69) AS ceiling, FLOOR(69.69) AS floor;
```

**PostgreSQL**

Para redondear datos numéricos, SQL ofrece estas 4 funciones: `CEIL`, `FLOOR`, `ROUND`, `TRUNC`.

Las funciones `CEIL` y `FLOOR` redondean un número al entero más cercano hacia arriba y hacia abajo, respectivamente.

```sql
SELECT CEIL(69.69) AS ceiling, FLOOR(69.69) AS floor;
```

| ceiling | floor |
| ------- | ----- |
| 70      | 69    |

Para redondear al entero más cercano existe la función `ROUND`: cualquier número cuya parte decimal sea mayor o igual que 0,5 lo redondea hacia arriba y, si no, hacia abajo.

```sql
SELECT ROUND(69.499), ROUND(69.5), ROUND(69.501);
```

| ROUND(69.499) | ROUND(69.5) | ROUND(69.501) |
| ------------- | ----------- | ------------- |
| 69            | 70          | 70            |

La función `ROUND` también permite redondear un número a una cantidad determinada de decimales. Para ello acepta un segundo argumento opcional con el número de decimales que quieres conservar.

```sql
SELECT ROUND(69.7171,1), ROUND(69.7171,2), ROUND(69.7171,3);
```

| ROUND(69.7171,1) | ROUND(69.7171,2) | ROUND(69.7171,3) |
| ---------------- | ---------------- | ---------------- |
| 69.7             | 69.72            | 69.717           |

El segundo argumento de `ROUND` también admite valores negativos. En ese caso, tantas cifras a la izquierda del punto decimal como indique el argumento pasan a ser cero y la parte decimal se descarta.

```sql
SELECT ROUND(1691.7,-1), ROUND(1691.7,-2), ROUND(1691.7,-3);
```

| ROUND(1691.7,-1) | ROUND(1691.7,-2) | ROUND(1691.7,-3) |
| ---------------- | ---------------- | ---------------- |
| 1690             | 1700             | 2000             |

**MySQL**

La función `TRUNCATE` es análoga a `ROUND` y también acepta un 2.º parámetro opcional, solo que, en lugar de redondear, simplemente descarta las cifras que sobran.

```sql
SELECT TRUNCATE(69.7979,1), TRUNCATE(69.7979,2), TRUNCATE(69.7979,3);
```

| TRUNCATE(69.7979,1) | TRUNCATE(69.7979,2) | TRUNCATE(69.7979,3) |
| ------------------- | ------------------- | ------------------- |
| 69.7                | 69.79               | 69.797              |

¿Y qué devolverá la siguiente expresión?

```sql
SELECT TRUNCATE(69.7979, -1);
```

**PostgreSQL**

La función `TRUNC` es análoga a `ROUND` y también acepta un 2.º parámetro opcional, solo que, en lugar de redondear, simplemente descarta las cifras que sobran.

```sql
SELECT TRUNC(69.7979,1), TRUNC(69.7979,2), TRUNC(69.7979,3);
```

| TRUNC(69.7979,1) | TRUNC(69.7979,2) | TRUNC(69.7979,3) |
| ---------------- | ---------------- | ---------------- |
| 69.7             | 69.79            | 69.797           |

¿Y qué devolverá la siguiente expresión?

```sql
SELECT TRUNC(69.7979, -1);
```

1. 69.7 — Si la función recibe un valor negativo como segundo argumento, tantas cifras a la izquierda del punto decimal como indique el argumento pasan a ser cero y la parte decimal se descarta.

2. 69 — Si la función recibe un valor negativo como segundo argumento, tantas cifras a la izquierda del punto decimal como indique el argumento pasan a ser cero y la parte decimal se descarta.

3. **Respuesta correcta:** 60 — ¡Buen trabajo 🤩, tienes toda la razón!

## Trabajo con números con signo

Cuando trabajas con datos numéricos que pueden contener valores negativos, te pueden resultar útiles las funciones `SIGN` y `ABS`.

La función `SIGN` devuelve `-1` si el número es negativo, `0` si es cero y `1` si es positivo.

```sql
SELECT SIGN(-69), SIGN(0), SIGN(69);
```

| SIGN(-69) | SIGN(0) | SIGN(69) |
| --------- | ------- | -------- |
| -1        | 0       | 1        |

La función `ABS` devuelve el valor absoluto de un número.

```sql
SELECT ABS(-69), ABS(0), ABS(69);
```

| ABS(-69) | ABS(0) | ABS(69) |
| -------- | ------ | ------- |
| 69       | 0      | 69      |
