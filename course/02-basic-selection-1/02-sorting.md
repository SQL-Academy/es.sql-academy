---
meta:
    title: "Ordenación de datos en SQL: la cláusula ORDER BY"
    description: "La cláusula de ordenación ORDER BY de SQL, ordenación por varias columnas y ejemplos de uso."
---

# Ordenación: la cláusula ORDER BY

Al ejecutar una consulta `SELECT`, las filas se devuelven por defecto
en un orden indeterminado. El orden real depende de cómo el SGBD combine
y recorra las tablas y de cómo estén dispuestos los datos en el disco, así que
no puedes fiarte de él. Para ordenar los registros
se usa la cláusula `ORDER BY`.

## Estructura general de una consulta con ORDER BY

```sql
SELECT campos_tabla FROM nombre_tabla
[WHERE condicion]
ORDER BY columna [ASC | DESC] [, ...];
```

- `campos_tabla` — las columnas que aparecerán en el resultado.
- `nombre_tabla` — la tabla de la que se seleccionan los datos.
- `condicion` (opcional) — qué filas se seleccionan antes de ordenar.
- `columna` — la columna por cuyos valores se ordenan las filas. Puedes indicar varias columnas
  separadas por comas.
- `ASC | DESC` (palabra clave, opcional) — el sentido de la ordenación: `ASC`, ascendente (por defecto); `DESC`, descendente. Valores: `ASC`, `DESC`.

Por ejemplo, vamos a mostrar los nombres de las aerolíneas de la tabla `Company` en orden alfabético:

```sql
SELECT name FROM Company ORDER BY name;
```

| name       |
| ---------- |
| Aeroflot   |
| Air_France |
| British_AW |
| Dale_avia  |
| Don_avia   |

## Orden ascendente y descendente para los tipos principales

**MySQL**

| Tipo de datos | ASC (ascendente)                                                                                                                        | DESC (descendente)                                                                                                    |
| :------------ | :-------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Tipo cadena   | Orden lexicográfico (alfabético) de la «A» a la «Z» <br /> <br /> Primero van los registros que empiezan por «a», después por «b», etc. | Orden lexicográfico de la «Z» a la «A» <br /> <br /> Primero van los registros que empiezan por «z», «y», etc.        |
| Tipo numérico | De menor a mayor                                                                                                                        | De mayor a menor                                                                                                      |
| Fecha y hora  | De la fecha/hora más antigua a la más reciente <br /> <br /> Por ejemplo, primero `01/01/2024` y después `01/02/2024`                   | De la fecha/hora más reciente a la más antigua <br /> <br /> Por ejemplo, primero `01/02/2024` y después `01/01/2024` |
| Tipo booleano | `false` va antes que `true`                                                                                                             | `true` va antes que `false`                                                                                           |
| Valores NULL  | Los valores `NULL` van primero                                                                                                          | Los valores `NULL` van al final                                                                                       |

**PostgreSQL**

| Tipo de datos | ASC (ascendente)                                                                                                                        | DESC (descendente)                                                                                                    |
| :------------ | :-------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Tipo cadena   | Orden lexicográfico (alfabético) de la «A» a la «Z» <br /> <br /> Primero van los registros que empiezan por «a», después por «b», etc. | Orden lexicográfico de la «Z» a la «A» <br /> <br /> Primero van los registros que empiezan por «z», «y», etc.        |
| Tipo numérico | De menor a mayor                                                                                                                        | De mayor a menor                                                                                                      |
| Fecha y hora  | De la fecha/hora más antigua a la más reciente <br /> <br /> Por ejemplo, primero `01/01/2024` y después `01/02/2024`                   | De la fecha/hora más reciente a la más antigua <br /> <br /> Por ejemplo, primero `01/02/2024` y después `01/01/2024` |
| Tipo booleano | `false` va antes que `true`                                                                                                             | `true` va antes que `false`                                                                                           |
| Valores NULL  | Los valores `NULL` van al final                                                                                                         | Los valores `NULL` van primero                                                                                        |

## Ordenación por varias columnas

Para ordenar los resultados por dos o más columnas, hay que indicarlas
separadas por comas.

```sql
ORDER BY columna_1 [ASC | DESC], columna_2 [ASC | DESC];
```

- `columna_1` — la columna por la que se ordenan las filas en primer lugar.
- `columna_2` — la columna por la que se ordenan las filas que tienen el mismo valor en `columna_1`.
- `ASC | DESC` (palabra clave, opcional) — el sentido de la ordenación para la columna detrás de la que aparece. Por defecto,
  `ASC`. Valores: `ASC`, `DESC`.

Los datos se ordenan por la primera columna, pero si hay varios registros con el mismo valor en la primera columna,
estos se ordenan por la segunda. No hay límite en el número de columnas por las que se puede ordenar.

> El sentido de la ordenación se aplica solo a la columna detrás de la que aparece.
>
> `ORDER BY columna_1, columna_2 DESC`
>
> no es lo mismo que
>
> `ORDER BY columna_1 DESC, columna_2 DESC`

Vamos a mostrar la información de los vuelos de la tabla `Trip`, ordenada por ciudad de salida en orden ascendente y por ciudad de llegada en orden descendente:

```sql
SELECT DISTINCT town_from, town_to FROM Trip
ORDER BY town_from, town_to DESC;
```

| town_from   | town_to     |
| ----------- | ----------- |
| London      | Singapore   |
| London      | Paris       |
| Moscow      | Rostov      |
| Paris       | Rostov      |
| Rostov      | Vladivostok |
| Rostov      | Paris       |
| Rostov      | Moscow      |
| Singapore   | London      |
| Vladivostok | Rostov      |

En este ejemplo, primero los registros se ordenan por la columna `town_from`. Después se aplica la ordenación descendente por la columna `town_to` dentro de los grupos de filas que tienen el mismo valor en la columna `town_from`.

## Demostración de la ordenación

La demostración interactiva está disponible [en la lección de SQL Academy](https://sql-academy.org/es/guide/sorting).
