---
meta:
    title: "Sintaxis básica de una consulta SQL"
    description: "Ejemplos de consultas SQL sencillas a una base de datos. Uso de alias en las consultas SQL."
---

# Sintaxis básica de una consulta SQL

Una de las funciones principales de SQL es obtener datos de un SGBD.
Para ello, SQL utiliza la sentencia `SELECT`. Veamos algunas consultas sencillas con él.

## Mostrar valores arbitrarios

Para empezar, es importante entender que con `SELECT` puedes mostrar no solo datos de las tablas de la base de datos,
sino también cualquier cadena, número, fecha, etc. Por ejemplo, así se muestra una cadena cualquiera:

```sql
SELECT 'Hello world'
```

## Mostrar todos los datos de una tabla

Para mostrar todas las columnas de una tabla concreta se usa el símbolo `*`. Echemos un vistazo al esquema de la base de datos
y mostremos los datos de una de sus tablas.

Diagrama ER de la base de datos Family: [abrir en SQL Academy](https://sql-academy.org/es/guide/basic-syntax-sql-query).

```sql
SELECT * FROM FamilyMembers
```

| member_id | status   | member_name       | birthday                 |
| --------- | -------- | ----------------- | ------------------------ |
| 1         | father   | Headley Quincey   | 1960-05-13T00:00:00.000Z |
| 2         | mother   | Flavia Quincey    | 1963-02-16T00:00:00.000Z |
| 3         | son      | Andie Quincey     | 1983-06-05T00:00:00.000Z |
| 4         | daughter | Lela Quincey      | 1985-06-07T00:00:00.000Z |
| 5         | daughter | Annie Quincey     | 1988-04-10T00:00:00.000Z |
| 6         | father   | Ernest Forrest    | 1961-09-11T00:00:00.000Z |
| 7         | mother   | Constance Forrest | 1968-09-06T00:00:00.000Z |

## Mostrar datos de columnas concretas de una tabla

Si solo necesitas la información de ciertas columnas de la tabla y no de todas a la vez,
puedes enumerar los nombres de las columnas separados por comas:

```sql
SELECT member_id, member_name FROM FamilyMembers
```

| member_id | member_name       |
| --------- | ----------------- |
| 1         | Headley Quincey   |
| 2         | Flavia Quincey    |
| 3         | Andie Quincey     |
| 4         | Lela Quincey      |
| 5         | Annie Quincey     |
| 6         | Ernest Forrest    |
| 7         | Constance Forrest |

## Alias

Si queremos mostrar algunas columnas de la tabla, pero que en el resultado aparezcan con otro nombre,
podemos usar alias.

Su sintaxis es bastante sencilla: hay que usar la palabra clave `AS`, como en el ejemplo de abajo:

```sql
SELECT member_id, member_name AS Name FROM FamilyMembers
```

| member_id | Name              |
| --------- | ----------------- |
| 1         | Headley Quincey   |
| 2         | Flavia Quincey    |
| 3         | Andie Quincey     |
| 4         | Lela Quincey      |
| 5         | Annie Quincey     |
| 6         | Ernest Forrest    |
| 7         | Constance Forrest |

También puedes prescindir de ella y escribir simplemente el nombre que quieras para la columna, separado por un espacio.

```sql
SELECT member_id, member_name Name FROM FamilyMembers
```

> Los alias pueden tener hasta 255 caracteres (incluidos espacios, dígitos y caracteres especiales).

## Ejercicios de autoevaluación

Esta es nuestra primera lección del módulo práctico. Hasta ahora las lecciones eran solo teóricas, pensadas para cubrir posibles lagunas en la teoría de las bases de datos relacionales.
Después de cada lección práctica te proponemos un grupo de tareas para resolver por tu cuenta, de modo que afiances enseguida lo que has aprendido.

Si te saltaste el módulo «Introducción», en concreto el artículo <a href="https://sql-academy.org/es/guide/intro-structure-of-course" target="_blank"> «Estructura del curso» </a>, donde se describe cómo funciona el bloque
«Ejercicios de autoevaluación» y su interfaz, te recomendamos <a href="https://sql-academy.org/es/guide/intro-structure-of-course" target="_blank"> volver a él </a>.
